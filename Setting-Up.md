# Setting Up

## Colors

### Background Color

Set the background color.

**Syntax**
```python
turtle.bgcolor('color')
```

**Example**
```python
turtle.bgcolor('white')
```

### Color

Set the pen color.

**Syntax**
```python
turtle.color('color')
```

**Example**
```python
turtle.color('black')
```

## Format

### Width

Set the width of the pen.

**Syntax**
```python
turtle.width(width in pixel)
```

**Example**
```python
turtle.width(10)
```

## Go to

Go to coordinates.

⚠️ **Important:** If you want to teleport to the coordinates without drawing a line, you must use the [Lift/Place pen](#liftplace-pen) command! 

**Syntax**
```python
turtle.goto(x,y)
```
**Example**
```python
turtle.goto(-250,250)
```

### Lift/Place pen
## Lift
```python
turtle.up()
```

## Place
```python
turtle.down()
```