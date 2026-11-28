---
  name: maze-dev-standard
  description: >
    Build, debug, and verify browser-based maze games with Canvas rendering,
    keyboard controls, player trail and AI reference path overlays, responsive
    neon UI, strict single-step movement, and Playwright MCP end-to-end tests.
    Use for any task involving maze gameplay, Canvas maze visuals, movement bugs,
    or visual acceptance testing.
  ---

  # Maze Dev Standard

  ## Purpose

  Build a playable maze game, not a passive maze animation.

  The player must be able to move through the maze, collide with walls, leave a
  visible trail, reveal an optional AI solution, and receive a completion summary
  that compares their route with the shortest route.

  Do not treat the AI path animation as the game. It is a reference feature only.

  ## Required player experience

  - Grid size defaults to 10 × 10.
  - Start is the top-left cell. Finish is the bottom-right cell.
  - The player moves one cell per key press.
  - Arrow keys and WASD are equivalent.
  - Pressing a direction into a wall does nothing except trigger feedback.
  - Reaching the finish opens a completion dialog.
  - The completion dialog shows:
    - player move count;
    - AI shortest move count;
    - whether the player matched or exceeded the optimum.

  ## Non-negotiable movement contract

  ### One press equals one cell

  Never add continuous movement while a key is held.

  - Ignore `event.repeat` in the global keydown handler.
  - Do not maintain a set of currently held movement keys.
  - Do not inspect held keys when a move animation finishes.
  - Do not automatically schedule another move from a held key.
  - Permit at most one buffered direction from a distinct key press while the
    current movement animation is playing.
  - A wall collision must not consume the buffered input or increase the move
    count.

  Use this model:

  ```js
  let moving = false;
  let bufferedDirection = null;

  function onDirectionKeyDown(event, direction) {
    if (event.repeat) return;

    if (moving) {
      // Only one extra press may be buffered.
      bufferedDirection = direction;
      return;
    }

    tryMove(direction);
  }

  function onMoveFinished() {
    moving = false;

    if (playerReachedGoal()) {
      finishGame();
      return;
    }

    const next = bufferedDirection;
    bufferedDirection = null;

    if (next) tryMove(next);
  }

  function tryMove(direction) {
    if (moving || gameWon) return;

    if (isWallInDirection(player, direction)) {
      playBlockedFeedback(direction); // No step count change.
      return;
    }

    moving = true;
    animatePlayerTo(direction);
    moveCount += 1; // Count only accepted moves.
  }
  ```

  ### Timing

  - Logical movement is instantaneous.
  - Visual interpolation is approximately 100–140 ms.
  - Never derive movement state from the visual animation alone.
  - During interpolation, block additional held-key movement.
  - On reset or new maze, clear:
    - active movement;
    - buffered direction;
    - collision/bump timers;
    - win dialog timers;
    - player trail;
    - win state.

  ### Collision feedback

  - Keep the player in its current logical cell.
  - Add a short positional shake of about 220–260 ms.
  - Briefly highlight the contacted wall in coral.
  - Do not increase move count.
  - Announce the blocked state with text such as “前方是墙，换个方向。”
  - Do not repeat the shake continuously because the key remains held.

  ## Game state model

  Keep these separate:

  - `maze`: immutable wall layout generated for the round.
  - `solution`: BFS result for the current maze.
  - `player`: current logical cell.
  - `playerPath`: history of accepted player positions.
  - `playerVisited`: unique cells for trail fills.
  - `steps`: accepted player moves.
  - `referenceVisible`: whether the AI path is shown.
  - `gameWon`: whether the player reached the goal.
  - visual-only state:
    - interpolation progress;
    - bump progress;
    - reference reveal progress;
    - win pulse.

  Never mutate the maze when drawing a player trail or AI path.

  ## AI reference behavior

  - Compute shortest path with BFS using four-directional movement and unit cost.
  - Hide the AI route by default on every new maze.
  - Hide the AI step count by default as well.
  - Toggle the route with a button and a keyboard shortcut such as `H`.
  - Use:
    - a semi-transparent gold dashed line for AI reference;
    - a solid luminous blue line for the player trail.
  - Update button state with `aria-pressed`.
  - When shown, change its label to “隐藏参考答案”.
  - The reveal can animate over about 600–800 ms.
  - Do not automatically show the answer before the player finishes.

  ## Visual standard

  Use a distinctive “deep-space navigation instrument” direction rather than
  generic black-and-purple cyberpunk.

  ### Core palette

  | Token | Value | Use |
  |---|---|---|
  | Abyss | `#041012` | page background |
  | Deep ink | `#071719` | panels |
  | Text | `#e4f2ed` | primary copy |
  | Muted | `#90aca5` | secondary copy |
  | Wall aqua | `#5ee2c5` | maze walls and scan highlights |
  | Player blue | `#74b6ff` | player token and trail |
  | Reference gold | `#ffc66d` | AI dashed path and primary actions |
  | Start lime | `#caf56b` | start marker and victory accent |
  | Finish coral | `#ff7768` | finish marker and collision feedback |

  ### Typography

  - Use at most two font families.
  - Use Syne or a similarly structural geometric face for display and numbers.
  - Use Manrope or a similarly readable sans-serif for UI text.
  - Use Chinese system fallbacks such as Noto Sans SC / Microsoft YaHei.
  - Keep small labels legible; avoid contrast below roughly 4.5:1 where possible.

  ### Layout

  - Make the maze the single visual hero.
  - Place controls in one restrained side console.
  - Avoid repeating rounded cards for every piece of information.
  - Target a complete 1440 × 900 desktop composition without accidental
    vertical scrolling.
  - Check 390 × 844 mobile layout for horizontal overflow.
  - Use hairline rules, precise spacing, and one accent color per function.

  ### Motion

  - Use motion in response to actions, not as constant decoration.
  - Keep entrance animation to one orchestrated reveal.
  - Keep authored movement around 120 ms.
  - Keep collision feedback around 240 ms.
  - Respect `prefers-reduced-motion`:
    - skip route reveal duration;
    - skip win pulse;
    - complete movement immediately while preserving single-step logic.

  ## Canvas rendering standard

  ### Canvas setup

  - Render in CSS pixels after applying device-pixel-ratio scaling.
  - Cap DPR at 2 for performance.
  - Recompute canvas backing-store size on container resize.
  - Use a `ResizeObserver`.
  - Redraw after canvas sizing and font loading.

  ### Geometry

  Compute a single geometry object:

  ```js
  {
    originX,
    originY,
    cellSize,
    boardSize
  }
  ```

  Use it for:

  - cell centers;
  - wall segments;
  - player marker;
  - trail endpoints;
  - AI dashed path;
  - start/finish markers.

  ### Draw order

  Use this order to preserve legibility:

  1. Canvas background and node lattice.
  2. Coordinate axes.
  3. AI reference path, if visible.
  4. Player visited-cell fills.
  5. Player blue trail.
  6. Maze walls.
  7. Start and finish markers.
  8. Collision wall highlight.
  9. Player token on top.

  This keeps walls crisp and the player always visible.

  ### Rendering rules

  - Draw walls in two passes:
    - a wide low-opacity glow;
    - a narrow bright line.
  - Use `shadowBlur` for neon glow, not an expensive CSS filter over the canvas.
  - Keep the player marker larger than the wall thickness.
  - Ensure the S/T labels remain readable even when the player occupies their cell.
  - Draw S/T callouts as small corner badges if the player marker covers them.

  ## Controls and accessibility

  - Global keydown handles arrows and WASD.
  - Call `preventDefault()` for movement keys.
  - Ignore movement when the completion dialog is open.
  - Buttons must have visible `:focus-visible` styles.
  - Update Canvas `aria-label` with the player position and move count.
  - Use an `aria-live` status message for blocked, reset, reference, and victory
    events.
  - Use a native `<dialog>` element for the completion overlay.
  - Make the victory comparison readable by both sighted and screen-reader users.
  - Provide text alongside color coding in the legend:
    - wall;
    - walkable cell;
    - start S;
    - finish T;
    - player trail;
    - reference answer.

  ## Completion dialog

  Content must include:

  - “🎉 通关成功” or equivalent.
  - Player steps.
  - AI minimum steps.
  - Difference:
    - “与 AI 的最少步数一致” when optimal;
    - “比 AI 的最少步数多 N 步” otherwise.
  - Actions:
    - new maze;
    - stay on the current board.

  The dialog must trap focus naturally and close with Escape.

  ## Playwright MCP acceptance workflow

  Use Playwright MCP when the user requests browser-level acceptance testing.

  ### Required tools

  - `browser_navigate`
  - `browser_press_key`
  - `browser_click`
  - `browser_wait_for`
  - `browser_evaluate`
  - `browser_take_screenshot`
  - optionally `browser_console_messages`

  ### Test sequence

  1. Navigate to the local `index.html`.
  2. Bring the page to the foreground. Headless browsers throttle background tabs,
     which can make animation-based tests falsely appear stuck.
  3. Wait until the game UI is ready.
  4. Determine the current maze seed and BFS path through the exposed test API,
     or generate a known seed.
  5. Press the first five valid directions using `browser_press_key`.
  6. After each key press, evaluate:
     - move count;
     - player coordinate;
     - expected coordinate from the BFS path.
  7. Assert:
     - step count increases by exactly 1 each time;
     - player coordinate matches the expected next cell;
     - no extra movement occurs after the key press.
  8. Click the reference button.
  9. Wait for the text “金色虚线已显示”.
  10. Assert:
      - reference visibility is true;
      - button `aria-pressed` is `"true"`;
      - AI step count is visible and numeric.
  11. Take a screenshot named `final-verified.png`.
  12. Confirm both visual layers are present:
      - blue player trail;
      - gold dashed AI reference path.

  ### Long-press regression test

  MCP's one-shot press tool may not simulate holding. In that case:

  - inject repeated keyboard events with `repeat: true` / `autoRepeat: true`;
  - verify the player still advances only one cell;
  - verify a fresh keydown after the repeats advances exactly one more cell.

  ### Test integrity

  - Pass only when both DOM state and screenshot evidence agree.
  - Do not claim a visual check passed if only the DOM was queried.
  - Do not hide failures caused by animation timing; wait for explicit state text
    or verify the step count after the move duration.
  - Include the test result data in the final response.

  ## Definition of done

  - [ ] Maze generated with connected, reproducible wall layout.
  - [ ] BFS shortest path computed separately from player movement.
  - [ ] One key press moves exactly one cell.
  - [ ] Holding a key does not auto-walk.
  - [ ] System key-repeat events are ignored.
  - [ ] One buffered move maximum during an animation.
  - [ ] Wall collision does not increase move count.
  - [ ] Blue player trail persists across moves.
  - [ ] AI route is gold, dashed, and hidden by default.
  - [ ] Reference toggle updates visual, metric, label, and `aria-pressed`.
  - [ ] Reset clears movement, trail, reference state, and victory state.
  - [ ] New maze resets all per-run state.
  - [ ] Victory dialog compares player and AI step counts.
  - [ ] Desktop 1440 × 900 has no accidental vertical overflow.
  - [ ] Mobile layout has no horizontal overflow.
  - [ ] Reduced-motion mode works.
  - [ ] No JavaScript exceptions in browser console.
  - [ ] Playwright MCP verification passes with screenshot evidence.
