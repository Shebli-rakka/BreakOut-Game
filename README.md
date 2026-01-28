# BreakOut Project

## 1) Math & Geometry (foundation)

### Vector2D (`vec2D.hpp`)
2D float vector used everywhere.
- Ops: `+ - * /`, comparisons, stream `<<`
- Length: `Magnitude()`, `Magnitude2()`, `distanceTo()`
- Geometry: `dot()`, `projectOnto()`, `angleBetween()`, `reflect()`
- Rotation: `Rotate(deg, pivot)`, `rotated(deg, pivot)`
- Const: `Vector2D::ZERO`

### Shape (`Shape.hpp`)
Abstract base class for point-based shapes.
- Stores: `std::vector<Vector2D> Points`
- Required: `getCenter()`
- Provided: `getPoints()` (default), `MoveBy(delta)`

### Triangle (`Triangle.hpp`)
3-point polygon (`Points[0..2]`).
- Access: `GetP0/P1/P2`, `SetP0/P1/P2`
- Geometry: `getCenter()`, `getArea()`, `containsPoint(p)`

### Circle (`Circle.hpp`)
Center + radius.
- Center: `Points[0]`, radius: `radius`
- API: `getCenter()`, `getRadius()`, `MoveTo(center)`
- Tests: `Intersects(other)`, `ContainsPoint(p)`

### AARectangle (`AARectangle.hpp`)
Axis-aligned rectangle.
- Corners: top-left `Points[0]`, bottom-right `Points[1]`
- API: `GetWidth()`, `GetHeight()`, `getCenter()`, `MoveTo()`
- Tests: `Intersects(other)`, `ContainsPoint(p)`
- Helpers: `Inset(rect, inset)`, `getPoints()` (often 4 corners)

### Line2D (`Line2D.hpp`)
Line segment defined by start/end points.
- Metrics: `Length()`, `Slope()`, `MidPoint()`
- Closest geometry: `ClosestPointTo(p, limitToSegment)`, `MinDistanceToPoint(p, limitToSegment)`

---

## 2) Engine Flow (scenes + input)

### Per-frame control flow
1. **Input**: `InputController` polls SDL → asks `GameController` for the action → executes the lambda.
2. **Update**: `App` calls `Update(dt)` on the **top scene** (a `GameScene` forwards to the `Game`).
3. **Draw**: `App` calls `Draw(screen)` on the **top scene** → display swap.

### Scene switching
- When `App` pushes a scene:
  - it calls `scene->Init()`
  - then connects input: `setGameController(scene->getGameController())`
- Result: **keyboard always targets the active (top) scene**.

### Key idea
- Input is generic (**InputController + GameController**).
- Gameplay is isolated inside **BreakOut**.
- Each `Scene` defines its controls by filling its own `GameController`.

---

## 3) BreakOut Gameplay (core module)

### BreakOut (`BreakOut : Game`)
Top-level game logic. Owns:
- `Paddle`, `Ball`, `LevelBoundary`
- levels: `std::vector<BreakoutGameLevel> mLevels`, `mCurrentLevel`
- state machine: `IN_SERVE`, `IN_PLAY`, `IN_GAME_OVER`
- lives (`mLives`) + bottom cutoff (`mYCutoff`)

What it does:
- `Init(GameController&)`: binds input (LEFT/RIGHT/ACTION) + resets the game.
- `Update(dt)`: runs the state machine + collisions + rules (lose life, next level, game over).
- `Draw(screen)`: draws ball, paddle, blocks, boundaries, and UI (lives).

---

## 4) Collisions & Level system (building blocks)

### BoundaryEdge + EdgeType
Represents a collision edge.
- `normal`: bounce direction
- `edge`: `Line2D`

### Excluder
Generic rectangle collider (`AARectangle` + 4 edges).
- `HasCollided(rect, edge)` → returns which edge was hit
- `GetCollisionOffset(rect)` → penetration correction
- `GetEdge(edgeType)` → access edge data

### LevelBoundary
World limits around the play area (wraps an `Excluder`).
- `HasCollided(ball, edge)` checks ball-wall collisions.

### Block (`Block : Excluder`)
Brick with HP and colors.
- `ReduceHP()`, `IsDestroyed()`, `Bounce(ball, edge)`, `Draw(screen)`
- `UNBREAKABLE = -1`

### BreakoutGameLevel
Container of blocks + level logic.
- Stores: `std::vector<Block> mBlocks`
- `Update(dt, ball)`: ball–block collisions + HP reduction
- `Draw(screen)`: draws non-destroyed blocks
- `IsLevelComplete()`: checks if all breakable blocks are gone
- `LoadLevelsFromFile(path)`: builds levels from a text layout file
