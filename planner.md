# General Structure 


**5 modules** 

1. Config - That loads and provides defaults via Serde/TOML
2. Tmux - The only module that is tmux and handles all tmux related logic 
3. Sources - Produce the suggested list of directories (fn `gather` once on startup - fn `filter` the list from gather for performance)
4. Tui - Its own ratatui render loop. Importantly it returns as desicion never changes anything to make sure terminal hand off remains clean and uncorrupted 
5. Main - A simple : load config --> set up terminal --> run TUI --> restore terminal --> hand off to tmux

Each module defines and returns its own error, `main` is the only place they are handled

---

**Server only commands**

e.g. `list-sessions`, `kill-session`, `rename-session`, `has-session`, etc

Communicate with the tmux server only and return. Importantly this can be done within the tui

**Terminal grabbing commands**

e.g. `switch-client`, `attach-session`

These must run after the tui is closed

These restrictions are because of how terminal state and event loops work. If the tui isnt closed and doesnt hand off to tmux the terminal will most likely stop working and corrupt 

It is crucial that at any point if there is a panic or issue the program must exit gracefully otherwise it will be stuck in raw mode and the terminal is effectively cooked. Proposed solution panic hooks and drop gaurds in conjunction with `color-erye` 

# Features

- Fuzzy search over existing sessions
  - Kill, Open, Rename sessions 
- Fuzzy search directories to open in new session 
  - Option to enter session name if nothing default to directory name 
- When opening the sessionzer to search delete etc this should be done with with ratatui with a matches drop down below it 
  - You should be able to manipulate (go through the drop down, delete, rename, etc) with nvim like keybinds
- If currently attached to a tmux session detach and attach new one (if you want to separate sessions just open a new terminal)
- Zioxide for initial matching 
- Fuzzy Search when Zioxide fails 
- Serde for config so its not hard coded and easily portable for other users
- Robust error handling using `color-erye` panic hooks and drop gaurds
