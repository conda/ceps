# CEP XXXX - A `freedesktop` platform for `menuinst`

<table>
<tr><td> Title </td><td> A <code>freedesktop</code> platform for <code>menuinst</code></td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td> Felix Häcker &lt;felix@prefix.dev&gt;</td></tr>
<tr><td> Created </td><td> Dec 2, 2026</td></tr>
<tr><td> Updated </td><td> Dec 2, 2026</td></tr>
<tr><td> Discussion </td><td> NA </td></tr>
<tr><td> Implementation </td><td> https://github.com/conda/rattler/pull/3279 </td></tr>
</table>

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
> "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as
> described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

## Abstract

This CEP extends the `menuinst` standard ([CEP 11][CEP11]) with a new platform, `freedesktop`.
Instead of generating a desktop file from keys in the menu JSON, a `freedesktop` menu item names the
_app ID_ of a desktop file that the package already ships in `$PREFIX/share/applications`.

The implementer exports that desktop file, together with all other integration files that belong to
the same app ID (such as icons and D-Bus services), into a directory the desktop session reads.
Desktop files and D-Bus services are adjusted where the environment requires it; all other files are
linked unchanged.

An app ID can be exported from only one environment at a time. If the same app ID is installed in
another environment, it is not exported from there.

## Motivation

On Linux, `menuinst` writes its own desktop file, built from the `platforms.linux` keys of the menu
JSON. This approach can't provide a complete desktop integration ([conda/menuinst#586][mi586],
[prefix-dev/pixi#7351][pixi7351]):

1. The desktop file is named `<menu_name>_<name>.desktop` instead of after the app ID. Desktop
   environments look applications up by desktop file ID, for example for notifications, media
   controls or matching a running window to its launcher.
2. Only keys known to the schema survive. All other parts of the desktop file are lost, for example
   translations (`Name[de]=…`) and desktop actions (`[Desktop Action …]`). Each new key would need a
   menuinst schema change.
3. `DBusActivatable=true` can be set, but no D-Bus service is installed, so D-Bus activation fails.
4. `Icon=` is a single absolute path, so there are no per-size icons, no `-symbolic` variants and no
   icon theme lookup.
5. There is no integration with desktop search, such as GNOME Shell search providers or KRunner
   plugins.

Applications built with build systems like Meson or CMake already install a complete set of these
files into `$PREFIX/share`. Duplicating them in the menu JSON means maintaining a second, incomplete
copy that drifts from upstream.

Flatpak solves the same problem without generating any of these files. It takes the files an
application ships, filters them by app ID, rewrites `Exec=` and exports them to the host. This CEP
follows that model.

## Specification

### Schema

The `platforms` object of a menu item gains an optional key, `freedesktop`:

```json
{
  "$schema": "https://schemas.conda.org/menuinst/menuinst-1-1-4.schema.json",
  "menu_name": "Ghostty",
  "menu_items": [
    {
      "name": "Ghostty",
      "description": "A fast, native terminal emulator",
      "command": ["{{ BIN_DIR }}/ghostty"],
      "platforms": {
        "freedesktop": {
          "app_id": "com.mitchellh.ghostty"
        },
        "osx": {}
      }
    }
  ]
}
```

Like `linux`, `osx` and `win`, the `freedesktop` object accepts every item-level key of CEP 11 as an
optional override, plus one platform-specific key:

| Key      | Type  | Default  | Description                                                                                                  |
| -------- | ----- | -------- | ------------------------------------------------------------------------------------------------------------ |
| `app_id` | `str` | REQUIRED | The app ID, i.e. the name of `$PREFIX/share/applications/<app_id>.desktop` without the `.desktop` extension. |

In the JSON schema, the `freedesktop` property of `Platforms` refers to a new `Freedesktop`
definition. Only `app_id` is shown below. The other properties are the same as for the other
platforms in CEP 11:

```json
"Freedesktop": {
  "type": "object",
  "additionalProperties": false,
  "required": ["app_id"],
  "properties": {
    "app_id": {
      "type": "string",
      "minLength": 1,
      "maxLength": 255,
      "pattern": "^[A-Za-z0-9_-]+(\\.[A-Za-z0-9_-]+)*$"
    }
  }
}
```

- A reverse-DNS app ID (`org.example.App`) is RECOMMENDED but not required. Desktop files with a
  single-token name (e.g. `emacs.desktop`) MAY be referenced as they are.
- The app ID is always given explicitly. Implementers MUST NOT discover desktop files on their own.
- A package that ships several desktop files declares one menu item per desktop file it wants
  exported.
- The `freedesktop` platform only uses the item-level keys `activate`, `precommand` and `precreate`.
  As for the other platforms, they can be overridden in the `freedesktop` object.
- The keys `name`, `description`, `command`, `icon`, `working_dir` and `terminal` are ignored,
  because the desktop file already provides this information. They are still REQUIRED or optional as
  defined in CEP 11, because other platforms of the same item use them.

### Hosts and interaction with `linux`

- `freedesktop` applies on hosts that follow the freedesktop.org specifications. For conda this is
  Linux.
- If a menu item has both `linux` and `freedesktop` entries, an implementer that supports
  `freedesktop` MUST use `freedesktop` and ignore `linux` on such hosts.
- `linux` remains part of the standard and is not deprecated by this CEP.

### Target locations

Implementers MUST place the exported files in the _export directory_ of the current mode:

| Mode   | Export directory                        |
| ------ | --------------------------------------- |
| User   | `$XDG_DATA_HOME/menuinst/exports/share` |
| System | `/usr/local/share`                      |

`$XDG_DATA_HOME` defaults to `~/.local/share` if it is not set (see the [XDG Base Directory
Specification][basedir]). The export directory takes the place of `$PREFIX/share`, and the rest of
the path stays the same.

Because all implementers use the same export directories, they see each other's exports, and the
rules in [One export per app ID](#one-export-per-app-id) also apply between them.

CEP 11 writes desktop files directly into `$XDG_DATA_HOME/applications`. This CEP uses a separate
directory instead, because not all consumers read `$XDG_DATA_HOME` (e.g. GNOME Shell search
providers).

#### Adding the user export directory to `XDG_DATA_DIRS`

The system export directory is part of the default `XDG_DATA_DIRS`. The user export directory is
not. It MUST be added to the `XDG_DATA_DIRS` of the desktop session. It SHOULD come before the
system directories, so that exported files take precedence over system files.

How the directory is added is up to the implementer. On systemd based sessions, an
[environment.d][environment-d] file such as the following works:

```text
XDG_DATA_DIRS="${XDG_DATA_HOME:-$HOME/.local/share}/menuinst/exports/share:${XDG_DATA_DIRS:-/usr/local/share/:/usr/share/}"
```

The session reads `XDG_DATA_DIRS` only at login, so exported applications appear after the next
login. If an implementer adds the directory, it SHOULD tell the user to log in again.

### Selected files

Only files that belong to the package that contains the menu JSON are considered. Files of
dependencies are never exported. Implementers MUST read and link the files as installed in
`$PREFIX`, after prefix replacement, not the files from the package archive.

A file name _matches_ the app ID if, after removing the extension listed in the table, it is equal
to `<app_id>`, or it starts with `<app_id>.` or `<app_id>-`. For example, for `org.example.App`,
`org.example.App.png`, `org.example.App-symbolic.svg` and `org.example.App.SearchProvider.ini`
match; `org.example.AppHelper.png` does not.

| Source (relative to `$PREFIX/share`)                                                     | Selection                                                                                                                                              | Handling |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `applications/<app_id>.desktop`                                                          | exactly this file                                                                                                                                      | rewrite  |
| any file below `icons/<theme>/` with extension `.png`, `.svg`, `.svgz`, `.xpm` or `.ico` | name matches the app ID, or is exactly an `Icon=` value (without an icon extension) from any group of the desktop file, or that value plus `-symbolic` | link     |
| `dbus-1/services/*.service`                                                              | name is `<app_id>` or starts with `<app_id>.` (e.g. `org.example.App.SearchProvider.service`); its `Name=` MUST equal the name without `.service`      | rewrite  |
| `mime/packages/*.xml`                                                                    | name matches the app ID                                                                                                                                | link     |
| `metainfo/*.xml`, `metainfo/releases/*.releases.xml`                                     | name matches the app ID                                                                                                                                | link     |
| `gnome-shell/search-providers/*.ini`                                                     | name matches the app ID                                                                                                                                | link     |
| `krunner/dbusplugins/*.desktop`                                                          | name matches the app ID                                                                                                                                | link     |

- `applications/<app_id>.desktop` MUST exist. If it is missing, the implementer MUST report an error
  for this menu item.
- If the `Name=` of a D-Bus service file is not equal to its file name without `.service`, the
  implementer MUST NOT export it and SHOULD report a warning. The rest of the menu item is still
  exported.
- "Link" means the exported file MUST be a symbolic link to the source file in `$PREFIX`. "Rewrite"
  means the exported file is a regular file with the changes described in [Rewriting](#rewriting),
  including the `X-Menuinst-Prefix` marker. Both are needed to tell which prefix a file belongs to
  (see [Ownership](#ownership)).
- An icon name in `Icon=` can differ from the app ID (e.g. `Icon=kdenlive` in
  `org.kde.kdenlive.desktop`), so two prefixes can ship an icon with the same name. Only the first
  one exports it, the second skips it with a warning and loses the icon when the first is removed.

### Rewriting

#### Desktop file

- Every `Exec=` key, in the `[Desktop Entry]` group and in every `[Desktop Action …]` group, MUST be
  rewritten so that the original command runs in the target environment, with `activate` and
  `precommand` applied as in CEP 11. Field codes MUST keep working. If `activate` is false and there
  is no `precommand`, the original value is kept unchanged. The program must then be on the session
  `PATH` or be given as an absolute path.
- `TryExec=` MUST be removed. A program named in `TryExec=` is looked up in the session `PATH`,
  which doesn't include the environment.
- The key `X-Menuinst-Prefix=<absolute path of PREFIX>` MUST be added to the `[Desktop Entry]`
  group.
- All other keys and groups MUST be kept unchanged.

#### D-Bus service file

See [D-Bus Activation in the Desktop Entry specification][desktop-dbus] and [starting services in
the D-Bus specification][dbus-activation].

- `Exec=` MUST be rewritten in the same way as in desktop files.
- If `Exec=` is kept unchanged (`activate` is false and there is no `precommand`), the package MUST
  already ship it with an absolute path, because D-Bus doesn't look up programs in `PATH`.
- `SystemdService=` MUST be removed, because systemd units are not exported.
- A comment `# X-Menuinst-Prefix=<absolute path of PREFIX>` MUST be added.

### Triggers

After exporting or removing files, implementers MUST refresh the caches of the export directory
(`<dir>` below):

| Files changed    | Command                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| Desktop file     | `update-desktop-database <dir>/applications`                                                     |
| Shared MIME info | `update-mime-database <dir>/mime`                                                                |
| Icons            | `gtk-update-icon-cache --force --ignore-theme-index <dir>/icons/<theme>` for each affected theme |
| D-Bus service    | Ask the session bus to reload its configuration (`ReloadConfig`)                                 |

Triggers are best effort. If a command is not available, implementers MAY skip it silently. If a
command fails, implementers SHOULD log a warning.

### One export per app ID

For each app ID and mode (user or system), the files of at most one environment are exported.
Environments can't share an app ID, because everything that makes up the integration is identified
by it.

#### Ownership

- A file in the export directory is _owned_ by a prefix if it is a symbolic link into that prefix,
  or a rewritten file whose `X-Menuinst-Prefix` marker names that prefix.
- An owned file is _stale_ if its source in the prefix no longer exists, e.g. because the prefix or
  the package was removed without removing the menu item.
- Any other file is _foreign_, e.g. a file the user created.

### Installing

- If `applications/<app_id>.desktop` doesn't exist in the export directory, is stale, or is owned by
  the same prefix, the implementer exports the menu item.
- If it is owned by another prefix, or is foreign, the implementer MUST NOT export anything for this
  menu item. It MUST report this to the user, naming the owning prefix if known.
- The same rule applies to every other file. Missing, stale and same-prefix files are replaced. An
  implementer MUST NOT overwrite a file in the export directory (icon, metainfo, …) that is owned by
  another prefix or is foreign. It MUST skip that file with a warning.
- Implementers SHOULD export the desktop file last. Desktop environments may react as soon as the
  desktop file appears, so all other files of the application should already exist by then.

To switch to another environment, it is enough to remove the menu item from the environment that
currently exports it and to install the menu item from the other one. The packages stay installed in
both environments.

### Removal

When a menu item is removed, implementers MUST delete every file in the export directory that the
item exported and that is still owned by its prefix. Afterwards, they MUST run the
[triggers](#triggers).

The user export directory MAY stay in `XDG_DATA_DIRS` when nothing is exported anymore. An empty or
missing directory has no effect.

### Updates

When a package is updated, implementers MUST remove the menu items of the old version and install
the menu items of the new version.

## Backwards Compatibility

- Adding an optional key is an _addition_ under SchemaVer, so the schema version becomes `1-1-4`.
  Documents without `freedesktop` stay valid and keep their meaning.
- Older implementers reject documents that use `freedesktop`. The `Platforms` definition has
  `additionalProperties: false`, and implementations validate on install, so a menu JSON that
  contains `freedesktop` is rejected as a whole by implementers that don't know the key.
- Existing `linux` menu items keep working unchanged.

## Alternatives

- Implementers could export shipped files without any menu JSON. This pushes the policy (which
  packages and files get exported) into each client, which goes against the goal of CEP 11 of a
  single, client-independent definition.
- The `linux` platform could be extended with more keys. This keeps duplicating upstream data and
  can't cover D-Bus services, icon themes or search providers without modelling each of their
  formats.

## References

- [CEP 11 - Define the `menuinst` standard][CEP11]
- [conda/ceps#98 - CEP 11: update schema to the latest menuinst][ceps98]
- [conda/menuinst#586 - Limitations on Linux/Freedesktop platforms][mi586]
- [prefix-dev/pixi#7351 - pixi global / menuinst limitations on linux/freedesktop
  platforms][pixi7351]
- [XDG Base Directory Specification][basedir]
- [systemd `environment.d`][environment-d]
- [Desktop Entry Specification][desktop-entry]
- [D-Bus Specification: message bus starting services][dbus-activation]
- [Icon Theme Specification][icon-theme]
- [Shared MIME-info Database][shared-mime]
- [GNOME Shell search provider][search-provider]
- [KRunner D-Bus plugin interface (`org.kde.krunner1`)][krunner-dbus]
- [Flatpak export logic][flatpak-exports]

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

[RFC2119]: https://www.ietf.org/rfc/rfc2119.txt
[CEP11]: https://github.com/conda/ceps/blob/main/cep-0011.md
[ceps98]: https://github.com/conda/ceps/pull/98
[mi586]: https://github.com/conda/menuinst/issues/586
[pixi7351]: https://github.com/prefix-dev/pixi/issues/7351
[basedir]: https://specifications.freedesktop.org/basedir/latest/
[environment-d]: https://www.freedesktop.org/software/systemd/man/latest/environment.d.html
[desktop-entry]: https://specifications.freedesktop.org/desktop-entry/latest/
[desktop-dbus]: https://specifications.freedesktop.org/desktop-entry/latest/dbus.html
[dbus-activation]:
  https://dbus.freedesktop.org/doc/dbus-specification.html#message-bus-starting-services
[icon-theme]: https://specifications.freedesktop.org/icon-theme/latest/
[shared-mime]: https://specifications.freedesktop.org/shared-mime-info/latest/
[krunner-dbus]:
  https://invent.kde.org/frameworks/krunner/-/blob/master/src/data/org.kde.krunner1.xml
[search-provider]: https://developer.gnome.org/documentation/tutorials/search-provider.html
[flatpak-exports]: https://github.com/flatpak/flatpak/blob/main/common/flatpak-dir.c
