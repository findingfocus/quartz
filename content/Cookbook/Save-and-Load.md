---
title: Save and Load
description: Persist high scores, settings, and nested save data across Desktop and Web.
---

Love2D gives each game its own safe save folder automatically (`love.filesystem.getSaveDirectory()`), which works on Desktop and in the browser (via IndexedDB).

## Saving a single value (zero libraries)

For something simple like a high score, plain text is all you need:

```lua
local highScore = 0

function loadSave()
  local raw = love.filesystem.read("highscore.txt")
  if raw then
    highScore = tonumber(raw) or 0
  end
end

function writeSave()
  love.filesystem.write("highscore.txt", tostring(highScore))
end

function love.load()
  loadSave()
end

-- call writeSave() when the score changes or on quit
function love.quit()
  writeSave()
end
```

## Saving full tables (Desktop + Web)

Once you want to save settings, inventories, or nested tables, drop in a single pure-Lua JSON file like [rxi/json.lua](https://github.com/rxi/json.lua). It works identically on Desktop and `love.js` web builds, and the save file stays human-readable for debugging:

```lua
local json = require("lib/json")
local save = { highScore = 0, muted = false, inventory = {} }

function writeSave()
  love.filesystem.write("save.json", json.encode(save))
end

function loadSave()
  local raw = love.filesystem.read("save.json")
  if raw then
    local data = json.decode(raw)
    if type(data) == "table" then
      save = data
    end
  end
end
```

## Binary saves with `bitser` (Desktop only)

If you want smaller binary `.bin` files on desktop (and don't want players hand-editing plain text), [bitser](https://github.com/gvx/bitser) serializes full Lua tables directly:

```lua
local bitser = require("lib/bitser")

function writeSave()
  love.filesystem.write("save.bin", bitser.dumps(save))
end

function loadSave()
  if love.filesystem.getInfo("save.bin") then
    local data = bitser.loadLoveFile("save.bin")
    if type(data) == "table" then
      save = data
    end
  end
end
```

> [!NOTE] Shipping to the web (`love.js`)?
> `bitser` depends on LuaJIT's `ffi`, which isn't available in `love.js` (plain Lua 5.1). If you use `bitser` on desktop, wrap `require("lib/bitser")` in `pcall` and fall back to `json` on web (or just use `save.json` everywhere).

## When it breaks

| Symptom | Fix |
| ------- | --- |
| Save lost after reinstall | Expected: the save folder lives outside your game folder by design |
| Corrupt save breaks the game | Delete the save file (find it via `love.filesystem.getSaveDirectory()`) and the game will recreate defaults |
| `module 'ffi' not found` on web | You required `bitser` in a `love.js` build; fall back to `json` for web |
