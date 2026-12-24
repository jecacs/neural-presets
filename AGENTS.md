# Working with Neural DSP presets

Keep documentation and commit messages in English. Each song folder contains native Neural DSP presets. Treat `.xml` files as binary and preserve their bytes when copying.

## Get and verify the collection

Use a clean checkout or extract a GitHub ZIP. If a checkout has local edits, preserve them and use a separate directory. For a fresh clone on macOS, run these commands.

```sh
git clone https://github.com/jecacs/neural-presets.git
cd neural-presets
shasum -a 256 -c SHA256SUMS
```

For a ZIP download, run the checksum command from the extracted repository root. Resolve checksum failures before installation.

## Match the plugin

Follow `artist/plugin/song/preset.xml` and use the [preset table](README.md#pick-a-tone) to select the requested sound. The two Nolly X presets for Cowboys From Hell differ in gain, EQ, effects and output level. Keep both when installing the collection.

| Folder | Product | Shared preset folder on macOS |
| --- | --- | --- |
| `mansur` | Archetype Misha Mansoor X | `/Library/Audio/Presets/Neural DSP/Archetype Misha Mansoor X/User/` |
| `nolly` | Archetype Nolly X | `/Library/Audio/Presets/Neural DSP/Archetype Nolly X/User/` |

The standalone app and VST3 for the same product share the User library. Copy each file once. For a different installation path, use **⋮ → Locate file** on an existing user preset or **⋮ → Import** in the matching product.

## Install on macOS

1. Confirm the matching product is installed. Search its User folder and subfolders for the same preset. Skip byte-identical copies. Preserve files with different settings and report the conflict.
2. To reproduce the original layout in Nolly X, put `The Last Baron - Outro Solo.xml` in `User/Mastodon/` and both `Domination Rhythm.xml` and `10's Solo.xml` in `User/Pantera/`. Create these subfolders if needed. Put the remaining presets directly in the matching product's User folder.
3. Copy without overwriting and compare the bytes. This example installs Time Solo from the repository root.

   ```sh
   source_file="Pink Floyd/mansur/Time/Time Solo.xml"
   destination="/Library/Audio/Presets/Neural DSP/Archetype Misha Mansoor X/User"
   test -d "$destination" && cp -n "$source_file" "$destination/" && cmp "$source_file" "$destination/Time Solo.xml"
   ```

4. Check for the preset under **User** when the application or plugin is available. If the list is stale, reopen the preset browser. Preserve unsaved work. Only switch the active preset, edit a project or enable monitoring when requested.
5. Report which files were installed, skipped or in conflict. Distinguish files checked on disk from presets seen in the application.

## Maintain the collection

- Keep one current file per distinct sound. Use Git history for revisions. Keep the filename stem and display name identical and omit guitar names and revision numbers from both.
- Preserve the plugin's internal format version and sound settings when renaming a preset.
- Keep the repository free of recordings, DAW projects, FX chains, scripts, factory libraries, external impulse responses and account data.
- Before publishing, check for personal file paths in presets, verify that the commit uses the intended public identity and update the README and checksums.

```sh
find Mastodon Pantera "Pink Floyd" -type f -name '*.xml' -exec shasum -a 256 {} + | LC_ALL=C sort -k 2 > SHA256SUMS
shasum -a 256 -c SHA256SUMS
```
