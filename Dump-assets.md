For IW games, acts will load the assets from [Cordycep](https://github.com/Scobalula/Cordycep).

The command to dump the pools is `dp [poolname]`, not all the pools are available for a dump.

For example, to dump all the ddl from bo4, start bo4 and then in the terminal run

```pwsh
acts dp ddl
```

It'll dump all the ddl files from the game memory.

For some assets, it is required to be in the corresponding mode or map. When using Cordycep, the corresponding fastfile should be loaded.