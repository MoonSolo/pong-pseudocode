# PONG PSEUDOCODE

This project has a simple goal : giving out the pseudocode of pong for
implementation in any language.

### Disclaimer

This text is intended for understandability and may not reflect all aspects
of what **PONG** is, a C implementation can be found in another repository
following that implementation logic.

# PSEUDOCODE

## Core Data Structures

```
STRUCT Vec2:
    x : float
    y : float

STRUCT Paddle:
    x, y : float
    width, height : float
    speed : float
    score : int

STRUCT Ball:
    x, y : float
    vx, vy : float
    radius : float
    base_speed : float
    max_speed : float

STRUCT GameState:
    screen_w, screen_h : int
    left_paddle : Paddle
    right_paddle : Paddle
    ball : Ball
    is_paused : bool
    is_running : bool
```

## Init and Ball Serve

```
FUNCTION reset_ball(state, serve_direction):
    // serve_direction is -1 (toward left) or +1 (toward right)
    state.ball.x = state.screen_w / 2.0
    state.ball.y = state.screen_h / 2.0

    // Pick a slight vertical angle so serves aren't flat horizontal lines
    angle = random_float_in_range(-0.35, 0.35)   // radians (~ -20 to +20 deg)
    speed = state.ball.base_speed

    state.ball.vx = serve_direction * speed * cos(angle)
    state.ball.vy = speed * sin(angle)
END FUNCTION

FUNCTION init_game(width, height):
    state.screen_w = width
    state.screen_h = height
    state.is_paused = false
    state.is_running = true

    paddle_w = 15.0
    paddle_h = 90.0
    margin   = 30.0

    state.left_paddle  = Paddle(margin, height / 2.0 - paddle_h / 2.0, paddle_w, paddle_h, 420.0, 0)
    state.right_paddle = Paddle(width - margin - paddle_w, height / 2.0 - paddle_h / 2.0, paddle_w, paddle_h, 420.0, 0)

    state.ball.radius     = 8.0
    state.ball.base_speed = 380.0
    state.ball.max_speed  = 850.0

    reset_ball(state, random_sign())   // -1 or +1
    RETURN state
END FUNCTION
```

## Input and Movement

```
FUNCTION handle_input(state, dt):
    IF quit_requested():
        state.is_running = false
        RETURN

    IF pause_toggled():
        state.is_paused = NOT state.is_paused
        RETURN

    IF state.is_paused:
        RETURN

    // Left paddle (W / S)
    IF key_down(KEY_W):
        state.left_paddle.y -= state.left_paddle.speed * dt
    IF key_down(KEY_S):
        state.left_paddle.y += state.left_paddle.speed * dt

    // Right paddle (Up / Down, or swap for simple AI)
    IF key_down(KEY_UP):
        state.right_paddle.y -= state.right_paddle.speed * dt
    IF key_down(KEY_DOWN):
        state.right_paddle.y += state.right_paddle.speed * dt

    // Clamp paddles inside top and bottom screen bounds
    state.left_paddle.y  = clamp(state.left_paddle.y, 0.0, state.screen_h - state.left_paddle.height)
    state.right_paddle.y = clamp(state.right_paddle.y, 0.0, state.screen_h - state.right_paddle.height)
END FUNCTION
```

## Physics and Score

```
FUNCTION aabb_circle_overlap(cx, cy, radius, rx, ry, rw, rh):
    // Find closest point on rectangle [rx..rx+rw, ry..ry+rh] to circle center (cx, cy)
    closest_x = clamp(cx, rx, rx + rw)
    closest_y = clamp(cy, ry, ry + rh)

    dx = cx - closest_x
    dy = cy - closest_y

    RETURN (dx * dx + dy * dy) <= (radius * radius)
END FUNCTION

FUNCTION bounce_off_paddle(ball, paddle, hit_from_left):
    // Normalize hit point to [-1.0, 1.0] relative to paddle center
    paddle_center_y = paddle.y + (paddle.height / 2.0)
    relative_y = (ball.y - paddle_center_y) / (paddle.height / 2.0)
    relative_y = clamp(relative_y, -1.0, 1.0)

    max_bounce_angle = 1.05   // ~60 degrees in radians
    bounce_angle = relative_y * max_bounce_angle

    // Increase speed gradually, capped at max_speed
    current_speed = sqrt(ball.vx * ball.vx + ball.vy * ball.vy)
    new_speed = min(current_speed * 1.05, ball.max_speed)

    dir_x = +1.0 IF hit_from_left ELSE -1.0
    ball.vx = dir_x * new_speed * cos(bounce_angle)
    ball.vy = new_speed * sin(bounce_angle)
END FUNCTION

FUNCTION update_physics(state, dt):
    IF state.is_paused:
        RETURN

    ball = state.ball
    ball.x += ball.vx * dt
    ball.y += ball.vy * dt

    // 1. Top & bottom wall collisions
    IF ball.y - ball.radius <= 0.0:
        ball.y = ball.radius
        ball.vy = abs(ball.vy)
    ELSE IF ball.y + ball.radius >= state.screen_h:
        ball.y = state.screen_h - ball.radius
        ball.vy = -abs(ball.vy)

    // 2. Left paddle collision (only when ball is moving left)
    IF ball.vx < 0.0 AND aabb_circle_overlap(ball.x, ball.y, ball.radius,
                                             state.left_paddle.x, state.left_paddle.y,
                                             state.left_paddle.width, state.left_paddle.height):
        ball.x = state.left_paddle.x + state.left_paddle.width + ball.radius
        bounce_off_paddle(ball, state.left_paddle, hit_from_left = true)
        play_sound(SFX_PADDLE)

    // 3. Right paddle collision (only when ball is moving right)
    IF ball.vx > 0.0 AND aabb_circle_overlap(ball.x, ball.y, ball.radius,
                                             state.right_paddle.x, state.right_paddle.y,
                                             state.right_paddle.width, state.right_paddle.height):
        ball.x = state.right_paddle.x - ball.radius
        bounce_off_paddle(ball, state.right_paddle, hit_from_left = false)
        play_sound(SFX_PADDLE)

    // 4. Scoring (left or right goal)
    IF ball.x + ball.radius < 0.0:
        state.right_paddle.score += 1
        play_sound(SFX_SCORE)
        reset_ball(state, serve_direction = -1)   // serve toward player who conceded
    ELSE IF ball.x - ball.radius > state.screen_w:
        state.left_paddle.score += 1
        play_sound(SFX_SCORE)
        reset_ball(state, serve_direction = +1)
END FUNCTION
```

## Process (main loop)

```
FUNCTION render(state):
    clear_screen(BLACK)

    // Center dashed line
    draw_dashed_vertical_line(x = state.screen_w / 2, dash_height = 12, gap = 10, color = GRAY)

    // Scores
    draw_text(int_to_string(state.left_paddle.score),  x = state.screen_w * 0.25, y = 40, color = WHITE)
    draw_text(int_to_string(state.right_paddle.score), x = state.screen_w * 0.75, y = 40, color = WHITE)

    // Paddles & ball
    draw_rect(state.left_paddle.x, state.left_paddle.y, state.left_paddle.width, state.left_paddle.height, WHITE)
    draw_rect(state.right_paddle.x, state.right_paddle.y, state.right_paddle.width, state.right_paddle.height, WHITE)
    draw_circle(state.ball.x, state.ball.y, state.ball.radius, WHITE)

    IF state.is_paused:
        draw_centered_text("PAUSED", color = YELLOW)

    present_frame()
END FUNCTION

FUNCTION main():
    state = init_game(800, 600)
    last_time = get_time_seconds()

    WHILE state.is_running:
        now = get_time_seconds()
        dt = now - last_time
        last_time = now

        // Cap dt so window drags or debugger pauses don't teleport the ball
        IF dt > 0.05:
            dt = 0.05

        handle_input(state, dt)
        update_physics(state, dt)
        render(state)
    END WHILE

    cleanup_graphics()
    RETURN 0
END FUNCTION
```
