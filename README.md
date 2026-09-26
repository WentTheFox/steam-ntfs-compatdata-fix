# steam-ntfs-compatdata-fix

Makes Proton games installed on an NTFS Steam library start again on
Linux.

## The problem

When an NTFS drive is mounted with the `windows_names` option (common in
fstab for drives shared with Windows), filenames containing `:` are
rejected. Proton builds each game's Wine prefix under the library's
`steamapps/compatdata/<appid>/pfx`, and part of that is creating the
`dosdevices/c:` drive link. On such a mount that fails with
`Invalid argument`, the prefix is left half-built, and the game exits a
second or so after you press Play, without any error dialog.

## What the script does

For every library listed in Steam's `libraryfolders.vdf` that lives on
an NTFS (`fuseblk`/`ntfs`/`ntfs3`) mount, it replaces
`steamapps/compatdata` with a symlink to a folder on the Linux drive:

```
/mnt/d/SteamLibrary/steamapps/compatdata
  -> ~/.local/share/Steam/steamapps/compatdata-mnt-d-SteamLibrary
```

Game files stay on the NTFS drive; only the (small) Wine prefixes move.

- Working prefixes are moved across.
- Broken prefixes (no `dosdevices/c:`) are left behind, so Proton
  creates them fresh on next launch.
- The original folder is renamed to `compatdata.ntfs-bak.<timestamp>`
  rather than deleted. Remove it once your games start.
- Libraries that aren't mounted, aren't NTFS, or are already linked are
  skipped, so it's safe to re-run, e.g. after adding a new library.

## Usage

Close Steam fully first (the script refuses to run while it's open),
then:

```sh
./steam-ntfs-compatdata-fix
```

Or put it on your `PATH`:

```sh
ln -s "$PWD/steam-ntfs-compatdata-fix" ~/.local/bin/
```

If your Steam install isn't at `~/.local/share/Steam`, point the script
at it:

```sh
STEAM_DIR=~/.steam/steam ./steam-ntfs-compatdata-fix
```

## Alternative

Removing `windows_names` from the mount options also lets Proton
create the prefix, but Windows can't open files with `:` in their
names, and Wine prefixes on NTFS still hit permission and performance
issues. Keeping prefixes on a Linux filesystem avoids all of that.
