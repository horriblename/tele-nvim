# tele-nvim

Open files in the parent session instead of a nested `:terminal` nvim session

Tested on nvim v0.11.5

## Features

- Mimics behavior of Vim's `--remote-wait`, `--remote-tab-wait` (somewhat)
- Automatically open files in parent session with no extra CLI flags (with
  [some setup](#automatically-open-files-in-parent-session))

## Non-Goals

- Managing a "global" nvim session. tele-nvim uses the $NVIM environment
  variable and does not attempt to look for sessions anywhere else. In other
  words, tele-nvim will only work when calling nvim in a `:terminal` session by
  default. [neovim-remote] might fit your use case more if you want to share an
  nvim session across multiple terminals.

## Usage

You can use the `tele.try_attach_parent()` function or the `:TeleRemoteWait`
command to open files in the parent nvim session.

The following section presents a few common usages of tele-nvim.

### Explicitly Opening Files in Parent Session and Wait for User Exit (like Vim `--remote-wait`)

```shell
nvim +TeleRemoteWait file.txt
```

### Run a Command in a Terminal in the Parent Session

```shell
nvim +TeleRemoteTerm -- echo hello
```

`:TeleRemoteTerm` passes the rest of the args to a `:term` call in the parent
session; the `--` is optional when no `--flags` are present. The example above
is equivalent to `nvim +TeleRemoteWait +'term echo hello'`. The terminal
window goes through the same window layout as normal buffers.

### Automatically Open Files in Parent Session

Add this to the start of you `init.lua`:

```lua
-- This tries to open arguments supplied in the parent session
local attached_parent, err = require("tele").try_attach_parent()
if attached_parent then
    -- optional, skip the rest of your init.lua and plugins since you probably
    -- won't use them
    vim.o.loadplugins = false
    vim.o.shada = ''
    vim.o.swapfile = false
    return
elseif err ~= nil
    vim.notify(err, vim.log.levels.ERROR)
end
```

Now open `nvim file.txt` in a nested terminal session, the file will be opened
in the parent session instead. Closing the window in the parent session also
closes the nested nvim session.

## Similar Plugins

- [neovim-remote]: written in python and must be invoked manually with the `nvr`
  command.

[neovim-remote]: https://github.com/mhinz/neovim-remote
