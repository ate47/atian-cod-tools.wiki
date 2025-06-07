acts contains a fast file loader, on the supported games, it allows extracting different kind of assets.

The tool has the name `fastfile`. The syntax is
```pwsh
acts fastfile -r <handler> <path/to/file.ff>
```

- `<handler>` is the handler to use to read the data
- `<path/to/file.ff>` is the fastfile location

The option `-R` prints the handlers list

```pwsh
acts fastfile -R
```

For example, to dump all the GSC script from the fastfile `zm_zod_patch.ff` of a Black Ops 3 install, the command is:

```pwsh
acts -d fastfile -r GscXString "O:\SteamLibrary\steamapps\common\Call of Duty Black Ops III\zone\zm_zod_patch.ff"
```

![output](https://github.com/user-attachments/assets/3d541be4-ca91-467c-89b8-0da699c68f01)

2 GSC dumpers are available, GscXString and GscXHash, to know which one to use, it is easy, >bo4 -> xhash, otherwise xstring. Note that the 2017 version of bo4 was using XString and not XHash.

## Oodle formats

Some games after bo3 are using the [Oodle compression](https://www.radgametools.com/oodle.htm), acts will need you to copy inside your acts the `oo2core_X_win64.dll` file of your Call of Duty install (X the version) into the `bin/deps` directory of acts.

## Patch files

Patch (`.fd` or `.fp`) files might be available with the fast file. In order to use get the latest version of the fastfile data, the patch should be loaded using the `-p` option.

## Game dumpers

To use game dependant dumpers, you might need a dump of your exe. To create one I suggest to use [Scylla](https://github.com/NtQuery/Scylla). 

This dump will then be handled by the `-g <exe>` option.

For example, to dump the assets using the Black Ops 3 dump tool, the command is

```pwsh
acts fastfile -r bo3 -g BlackOps3_dump.exe "O:\SteamLibrary\steamapps\common\Call of Duty Black Ops III\zone\"
```

**If the data aren't loaded with the right exe dump, this command will most likely fail. Do not use fast files without their patch or with old exe dump if you don't know what you're doing**

(some assets might not be available to dump)

## Pool container

TODO: To be implemented