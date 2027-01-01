---
title: Your First Game
description: Build Pong start-to-finish in one sitting — paddles, ball, scoring, and win state.
---

One sitting, one playable game. Clone the [[Starter-Template/index|Starter Template]] and open `states/PlayState.lua` — every block below goes there (keep `PlayState = Class{__includes = BaseState}` at line 1). It runs at every step.

```bash
git clone https://github.com/findingfocus/love2d-starter.git my-game
cd my-game
love .
```

> [!NOTE] New to `PlayState:`?
> Think of `PlayState:enter()`, `PlayState:update(dt)`, and `PlayState:render()` as `love.load()`, `love.update(dt)`, and `love.draw()` — just scoped to the gameplay screen. The starter template also gives you `VIRTUAL_WIDTH` (`600`) and `VIRTUAL_HEIGHT` (`375`) so coordinates fit every window automatically.

## Step 1 — Window + paddles (run this first)

File: `states/PlayState.lua` — set positions in `enter`, draw paddles in `render`.

```lua
local PADDLE_W, PADDLE_H = 12, 70
local leftY, rightY = 150, 150

function PlayState:enter()
  leftY = (VIRTUAL_HEIGHT - PADDLE_H) / 2
  rightY = (VIRTUAL_HEIGHT - PADDLE_H) / 2
end

function PlayState:render()
  love.graphics.rectangle("fill", 20, leftY, PADDLE_W, PADDLE_H)
  love.graphics.rectangle("fill", VIRTUAL_WIDTH - 20 - PADDLE_W, rightY, PADDLE_W, PADDLE_H)
end
```

Run with `love .` — title screen, press Enter, two white bars. Win #1.

## Step 2 — Move the left paddle

File: `states/PlayState.lua` — add `update`.

```lua
function PlayState:update(dt)
  local speed = 260
  if love.keyboard.isDown("w") then leftY = leftY - speed * dt end
  if love.keyboard.isDown("s") then leftY = leftY + speed * dt end
  leftY = math.max(0, math.min(VIRTUAL_HEIGHT - PADDLE_H, leftY))
  -- right paddle: simple AI follows ball (added in step 4)
end
```

## Step 3 — Ball that bounces

File: `states/PlayState.lua` — ball vars at top of file, move in `update`, draw in `render`.

```lua
local BALL_R = 7
local ballX, ballY = VIRTUAL_WIDTH / 2, VIRTUAL_HEIGHT / 2
local ballDX, ballDY = 240, 150

function PlayState:update(dt)
  -- (keep paddle code from step 2)
  ballX = ballX + ballDX * dt
  ballY = ballY + ballDY * dt
  if ballY < BALL_R or ballY > VIRTUAL_HEIGHT - BALL_R then
    ballDY = -ballDY
  end
end

function PlayState:render()
  -- (keep paddle drawing)
  love.graphics.circle("fill", ballX, ballY, BALL_R)
end
```

## Step 4 — Paddle collision, scoring, and win state

File: `states/PlayState.lua` — score vars + `resetBall` at top of file, merge into `enter` / `update` / `render`.

```lua
local WIN_SCORE = 5
local leftScore, rightScore = 0, 0

local function resetBall(dir)
  ballX, ballY = VIRTUAL_WIDTH / 2, VIRTUAL_HEIGHT / 2
  ballDX = 240 * dir
  ballDY = 150 * (math.random() > 0.5 and 1 or -1)
end

function PlayState:enter()
  leftY = (VIRTUAL_HEIGHT - PADDLE_H) / 2
  rightY = (VIRTUAL_HEIGHT - PADDLE_H) / 2
  leftScore, rightScore = 0, 0
  resetBall(1)
end

function PlayState:update(dt)
  -- left paddle movement
  local speed = 260
  if love.keyboard.isDown("w") then leftY = leftY - speed * dt end
  if love.keyboard.isDown("s") then leftY = leftY + speed * dt end
  leftY = math.max(0, math.min(VIRTUAL_HEIGHT - PADDLE_H, leftY))

  -- simple right-paddle AI
  local rightCenter = rightY + PADDLE_H / 2
  if ballY > rightCenter + 6 then rightY = rightY + 210 * dt end
  if ballY < rightCenter - 6 then rightY = rightY - 210 * dt end
  rightY = math.max(0, math.min(VIRTUAL_HEIGHT - PADDLE_H, rightY))

  -- ball motion + top/bottom bounce
  ballX = ballX + ballDX * dt
  ballY = ballY + ballDY * dt
  if ballY < BALL_R then ballY = BALL_R; ballDY = math.abs(ballDY) end
  if ballY > VIRTUAL_HEIGHT - BALL_R then ballY = VIRTUAL_HEIGHT - BALL_R; ballDY = -math.abs(ballDY) end

  -- collide with left paddle
  local leftEdge = 20 + PADDLE_W + BALL_R
  if ballX <= leftEdge and ballX >= 20 and ballY >= leftY and ballY <= leftY + PADDLE_H then
    ballDX = math.abs(ballDX)
    ballX = leftEdge
  end

  -- collide with right paddle
  local rightX = VIRTUAL_WIDTH - 20 - PADDLE_W
  local rightEdge = rightX - BALL_R
  if ballX >= rightEdge and ballX <= rightX + PADDLE_W and ballY >= rightY and ballY <= rightY + PADDLE_H then
    ballDX = -math.abs(ballDX)
    ballX = rightEdge
  end

  -- score + win check
  if ballX < 0 then
    rightScore = rightScore + 1
    resetBall(1)
  elseif ballX > VIRTUAL_WIDTH then
    leftScore = leftScore + 1
    resetBall(-1)
  end

  if leftScore >= WIN_SCORE or rightScore >= WIN_SCORE then
    gStateMachine:change("win")
  end
end

function PlayState:render()
  love.graphics.rectangle("fill", 20, leftY, PADDLE_W, PADDLE_H)
  love.graphics.rectangle("fill", VIRTUAL_WIDTH - 20 - PADDLE_W, rightY, PADDLE_W, PADDLE_H)
  love.graphics.circle("fill", ballX, ballY, BALL_R)
  love.graphics.printf(leftScore .. " : " .. rightScore, 0, 15, VIRTUAL_WIDTH, "center")
end
```

> [!TIP]
> Two-player mode: replace the AI lines with `love.keyboard.isDown("up")` / `love.keyboard.isDown("down")` for `rightY`. Instant party game.

## When it breaks

| Symptom | Fix |
| ------- | --- |
| Ball tunnels through paddle at high speed | Clamp `ballX` to the paddle edge on hit like above, or lower speed |
| Paddle leaves screen | Keep `math.max(0, math.min(VIRTUAL_HEIGHT - PADDLE_H, ...))` at the end of update |
| Everything moves too fast/slow | You forgot `* dt` — search for it |

## You shipped a game loop!

You now know: state, input, movement, collision, scoring, reset. Everything else is variations. And it's already in the right home — `states/PlayState.lua` — so every [[Cookbook/index|Cookbook]] recipe drops straight in. Next:

- Clean it up with [[Cookbook/Game-States|Game States]] (title → play → win)
- Add sound with [[Cookbook/Audio|Audio]]
- Share it with [[Distribution/index|Distribution]]
