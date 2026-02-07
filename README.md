# Pong Game

A classic Pong game built with Python Turtle graphics. Two-player paddle game with ball physics and score tracking.

## Features

- **Two-Player Gameplay**: Player vs Computer or Player vs Player
- **Paddle Control**: Use keyboard to move paddles up and down
- **Ball Physics**: Realistic ball movement with collision detection
- **Score Tracking**: Keep track of score for both players
- **Smooth Animation**: Turtle graphics with frame updates
- **Bounce Physics**: Ball bounces off walls and paddles

## How to Play

1. **Run the game**: `python main.py`

2. **Left Paddle Controls**:
   - **W** - Move up
   - **S** - Move down

3. **Right Paddle Controls**:
   - **Up Arrow** - Move up
   - **Down Arrow** - Move down

4. **Objective**: Don't let the ball pass your paddle! First to 11 points wins.

## File Structure

```
pong/
├── main.py              # Game entry point
├── paddle.py            # Paddle class
├── ball.py              # Ball class
├── scoreboard.py        # Scoreboard class
├── plan.txt             # Game design plan
└── __pycache__/
```

## Requirements

- Python 3.x (turtle is included)

## Game Components

### Paddle Class (`paddle.py`)

```python
class Paddle:
    def __init__(self, position):
        self.screen = turtle.Screen()
        self.paddle = turtle.Turtle()
        self.paddle.shape("square")
        self.paddle.shapesize(stretch_wid=1, stretch_len=5)
        self.paddle.color("white")
        self.paddle.penup()
        self.paddle.goto(position)
    
    def up(self):
        y = self.paddle.ycor()
        if y < 250:
            self.paddle.sety(y + 20)
    
    def down(self):
        y = self.paddle.ycor()
        if y > -250:
            self.paddle.sety(y - 20)
```

### Ball Class (`ball.py`)

```python
class Ball:
    def __init__(self):
        self.ball = turtle.Turtle()
        self.ball.shape("circle")
        self.ball.color("white")
        self.ball.penup()
    
    def move(self):
        x = self.ball.xcor() + self.x_move
        y = self.ball.ycor() + self.y_move
        self.ball.goto(x, y)
    
    def bounce_y(self):
        self.y_move *= -1
    
    def bounce_x(self):
        self.x_move *= -1
        self.move_speed *= 0.9  # Increase speed
    
    def reset_position(self):
        self.ball.goto(0, 0)
        self.move_speed = 0.1
        self.bounce_x()
```

### Scoreboard Class (`scoreboard.py`)

```python
class Scoreboard:
    def __init__(self):
        self.l_score = 0
        self.r_score = 0
        self.scoreboard = turtle.Turtle()
        self.scoreboard.penup()
        self.scoreboard.color("white")
        self.scoreboard.hideturtle()
        self.update_scoreboard()
    
    def update_scoreboard(self):
        self.scoreboard.clear()
        self.scoreboard.goto(-100, 250)
        self.scoreboard.write(self.l_score, align="center", font=("Courier", 24, "normal"))
        self.scoreboard.goto(100, 250)
        self.scoreboard.write(self.r_score, align="center", font=("Courier", 24, "normal"))
    
    def l_point(self):
        self.l_score += 1
        self.update_scoreboard()
    
    def r_point(self):
        self.r_score += 1
        self.update_scoreboard()
```

### Main Game Loop (`main.py`)

```python
from turtle import Turtle, Screen
from paddle import Paddle
from ball import Ball
from scoreboard import Scoreboard
import time

# Setup
screen = Screen()
screen.setup(width=800, height=600)
screen.bgcolor("black")
screen.title("Pong")
screen.tracer(0)

# Game objects
r_paddle = Paddle((350, 0))
l_paddle = Paddle((-350, 0))
ball = Ball()
scoreboard = Scoreboard()

# Controls
screen.listen()
screen.onkey(r_paddle.up, "Up")
screen.onkey(r_paddle.down, "Down")
screen.onkey(l_paddle.up, "w")
screen.onkey(l_paddle.down, "s")

# Game loop
game_is_on = True
while game_is_on:
    time.sleep(ball.move_speed)
    screen.update()
    ball.move()
    
    # Detect wall collision
    if ball.ycor() > 280 or ball.ycor() < -280:
        ball.bounce_y()
    
    # Detect paddle collision
    if (ball.xcor() > 320 and 
        ball.ycor() < r_paddle.paddle.ycor() + 50 and 
        ball.ycor() > r_paddle.paddle.ycor() - 50):
        ball.bounce_x()
    
    if (ball.xcor() < -320 and 
        ball.ycor() < l_paddle.paddle.ycor() + 50 and 
        ball.ycor() > l_paddle.paddle.ycor() - 50):
        ball.bounce_x()
    
    # Detect miss
    if ball.xcor() > 380:
        ball.reset_position()
        scoreboard.l_point()
    
    if ball.xcor() < -380:
        ball.reset_position()
        scoreboard.r_point()

screen.exitonclick()
```

## Game Physics

### Ball Movement

- Moves continuously with speed that increases on paddle hits
- Bounces off top and bottom walls
- Resets position when out of bounds
- Speed increases slightly after each paddle collision

### Paddle Movement

- Each paddle confined to screen bounds
- Smooth movement with keyboard input
- Can't go above y=250 or below y=-250

### Collision Detection

- Wall collision: Check y-coordinate
- Paddle collision: Check x and y coordinate ranges
- Miss detection: Ball goes beyond paddle area

## Game Rules

1. Ball starts in center
2. One player serves by letting ball hit top/bottom wall
3. Players take turns hitting ball with paddles
4. Each miss = 1 point to opposing player
5. First to 11 points wins
6. Ball speeds up slightly after each paddle hit

## Customization

### Change Paddle Color

```python
self.paddle.color("red")
```

### Change Ball Speed

```python
self.move_speed = 0.05  # Faster (lower number)
```

### Change Game Speed

```python
time.sleep(0.05)  # Faster game
```

### Change Winning Score

```python
if scoreboard.l_score >= 21:  # First to 21
```

### Change Paddle Size

```python
self.paddle.shapesize(stretch_wid=1, stretch_len=8)  # Longer paddle
```

### Change Ball Size

```python
self.ball.shapesize(stretch_len=1.5, stretch_wid=1.5)  # Larger ball
```

## Difficulty Levels

### Easy

```python
time.sleep(0.15)  # Slower game
ball.move_speed = 0.05
```

### Medium

```python
time.sleep(0.1)   # Default
ball.move_speed = 0.1
```

### Hard

```python
time.sleep(0.05)  # Faster game
ball.move_speed = 0.05
```

## Enhancement Ideas

1. **AI Opponent**: Computer-controlled right paddle

   ```python
   def ai_move(ball_y, paddle_y):
       if paddle_y < ball_y:
           return "up"
       elif paddle_y > ball_y:
           return "down"
   ```

2. **Sound Effects**: Add beep on paddle/wall hit
3. **Power-ups**: Special ball types, paddle size changes
4. **Ball Spin**: Change ball direction based on paddle hit location
5. **Different Game Modes**: Tournament, timed rounds
6. **High Score Tracking**: Save and display best scores
7. **Ball Trail**: Show ball path with line
8. **Multi-ball**: Play with multiple balls

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| W | Left paddle up |
| S | Left paddle down |
| ↑ | Right paddle up |
| ↓ | Right paddle down |

## Turtle Graphics Reference

```python
turtle.shape("square")        # Change shape
turtle.color("white")         # Set color
turtle.shapesize(wid, len)    # Resize turtle
turtle.penup()                # Don't draw
turtle.pendown()              # Draw
turtle.goto(x, y)             # Move to position
turtle.xcor(), turtle.ycor()  # Get coordinates
```

## Troubleshooting

**Game is too fast?**

- Increase `time.sleep()` value

**Game is too slow?**

- Decrease `time.sleep()` value

**Paddles not moving?**

- Check keyboard controls are bound correctly
- Check paddle position methods

**Ball not bouncing?**

- Check collision detection coordinates
- Verify ball bounds are correct

## Project Learning

This project teaches:

- Object-oriented programming
- Turtle graphics
- Game loops
- Collision detection
- Keyboard input handling
- Class organization

## Resources

- Turtle Graphics: <https://docs.python.org/3/library/turtle.html>
- Game Development: <https://en.wikipedia.org/wiki/Pong>
- Collision Detection: <https://en.wikipedia.org/wiki/Collision_detection>

## Fun Facts

- Original Pong released in 1972
- First successful video game
- Inspired by table tennis (ping pong)
- Still played competitively today

Play Pong! 🏓
