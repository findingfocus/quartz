---
title: Web Distribution
description: Compile your Love2D game with love.js and embed it on any website.
---

Share to multiple devices, no install, playtest in seconds.

## Steps

1. **Package**:

   ```bash
   # from your project folder
   zip -9 -r mygame.love . -x "*.git*" "*.gitignore"
   ```
2. **Build** with [love.js](https://github.com/Davidobot/love.js):

   ```bash
   love.js mygame.love mygame -c -t "My Game"
   ```

   Outputs `game.data`, `game.js`, `love.js`, `love.wasm`, and `index.html` into a folder called `mygame/`.
3. **Test locally:** `cd mygame && python3 -m http.server 8000`
4. **Embed on your site** — upload the contents of `mygame/` to your host (e.g. inside a `games/mygame/` folder) and embed it with a plain HTML iframe:

   ```html
   <!-- Replace width/height with your game's dimensions (from conf.lua) -->
   <iframe
     src="games/mygame/index.html"
     width="1280"
     height="720"
     style="border: none; max-width: 100%; height: auto; aspect-ratio: 16/9;"
     allowfullscreen
   ></iframe>
   ```

I automate all of this with a one-command `build.sh` — full script with cleanup and compatibility mode (`-c`) is documented in [[Web Distribution Script|Web Distribution (full script)]]. *(Note: that script outputs into `dist/web/`.)*

## When it breaks

| Symptom                                  | Fix                                                                      |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| Black screen, console shows memory error | Rebuild with more memory `-m 67108864`                                   |
| Game works locally, not on server        | Serve over HTTP (not `file://`) + check MIME for `.wasm`                 |
| `love.js: command not found`             | Install globally via `npm install -g love.js` and verify it's in your `PATH` |
| `module 'ffi' not found`                 | `love.js` runs Lua 5.1 (not LuaJIT), so FFI-based libs like `bitser` fail on web — guard with `pcall` and fall back to pure-Lua JSON |
| `Syntax error: '=' expected near ...`    | Lua 5.1 doesn't support LuaJIT's `goto` / `::label::` — replace `goto` with `break` |
| `nesting of [[...]] is deprecated`       | Lua 5.1 rejects nested `--[[` inside a block comment — close the outer `--]]` first or use `--[=[ ... ]=]` |

> [!TIP]
> Desktop LÖVE runs **LuaJIT**, while `love.js` runs standard **Lua 5.1**. If your game works on desktop but throws a blue error screen in the browser, it's almost always a LuaJIT-only feature (`ffi`, `goto`, or nested `--[[` comments) — and remember to hard-refresh (`Cmd+Shift+R` / `Ctrl+Shift+R`) after rebuilding so the browser doesn't serve a cached `game.data`.
