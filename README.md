# Raylib Library

The `Raylib` library provides graphics, window management, audio, and input functionality through the Raylib C# extension for [NOVA](https://github.com/nyxx12388/NOVA).

To use the library, make sure the Raylib extension DLL is installed in your project's `extensions` directory.

## Getting Started

Create a window using `Raylib.initWindow()`:

```javascript
Raylib.initWindow(800, 600, "My NOVA Application");

while not Raylib.windowShouldClose() {
    Raylib.beginDrawing();

    Raylib.clearBackground(30, 30, 30);

    Raylib.drawText("Hello, NOVA!", 20, 20, 30, 255, 255, 255);

    Raylib.endDrawing();
}

Raylib.closeWindow();
```

The drawing functions must be called between `Raylib.beginDrawing()` and `Raylib.endDrawing()`.

---

## Window Management

### `Raylib.initWindow(width, height, name)`

Initializes a window.

| Argument | Type | Description |
|---|---|---|
| `width` | Integer | Window width in pixels |
| `height` | Integer | Window height in pixels |
| `name` | String | Window title |

**Example:**
```javascript
Raylib.initWindow(1280, 720, "NOVA Window");
```

The current implementation accesses all three arguments, so the window name must be provided.

### `Raylib.closeWindow()`

Closes the current window.

**Example:**
```javascript
Raylib.closeWindow();
```

### `Raylib.windowShouldClose()`

Returns whether the window should close.

**Returns:** Boolean

**Example:**
```javascript
while (not Raylib.windowShouldClose()) {
    // Application loop
}
```

---

## Drawing

### `Raylib.beginDrawing()`

Begins a drawing frame.

### `Raylib.endDrawing()`

Ends the current drawing frame and displays its contents.

**Example:**
```javascript
Raylib.beginDrawing();

Raylib.clearBackground(20, 20, 20);
Raylib.drawRect(100, 100, 200, 100, 255, 0, 0);

Raylib.endDrawing();
```

### `Raylib.clearBackground(red, green, blue)`

Sets the background color of the current frame.

| Argument | Type | Description |
|---|---|---|
| `red` | Integer | Red component (0–255) |
| `green` | Integer | Green component (0–255) |
| `blue` | Integer | Blue component (0–255) |

**Example:**
```javascript
Raylib.clearBackground(30, 30, 30);
```

### `Raylib.drawRect(x, y, width, height, red, green, blue)`

Draws a filled rectangle.

| Argument | Type | Description |
|---|---|---|
| `x` | Integer | Horizontal position |
| `y` | Integer | Vertical position |
| `width` | Integer | Rectangle width |
| `height` | Integer | Rectangle height |
| `red` | Integer | Red component |
| `green` | Integer | Green component |
| `blue` | Integer | Blue component |

**Example:**
```javascript
Raylib.drawRect(100, 100, 200, 100, 255, 0, 0);
```

### `Raylib.drawEllipse(x, y, radiusX, radiusY, red, green, blue)`

Draws a filled ellipse.

| Argument | Type | Description |
|---|---|---|
| `x` | Integer | Horizontal center position |
| `y` | Integer | Vertical center position |
| `radiusX` | Integer | Horizontal radius |
| `radiusY` | Integer | Vertical radius |
| `red` | Integer | Red component |
| `green` | Integer | Green component |
| `blue` | Integer | Blue component |

**Example:**
```javascript
Raylib.drawEllipse(400, 300, 80, 50, 0, 150, 255);
```

### `Raylib.drawLine(x1, y1, x2, y2, red, green, blue)`

Draws a line between two positions.

| Argument | Type | Description |
|---|---|---|
| `x1` | Integer | Starting X position |
| `y1` | Integer | Starting Y position |
| `x2` | Integer | Ending X position |
| `y2` | Integer | Ending Y position |
| `red` | Integer | Red component |
| `green` | Integer | Green component |
| `blue` | Integer | Blue component |

**Example:**
```javascript
Raylib.drawLine(100, 100, 500, 300, 255, 255, 255);
```

### `Raylib.drawText(content, x, y, fontSize, red, green, blue)`

Draws text on the screen.

| Argument | Type | Description |
|---|---|---|
| `content` | String | Text to display |
| `x` | Integer | Horizontal position |
| `y` | Integer | Vertical position |
| `fontSize` | Integer | Text size |
| `red` | Integer | Red component |
| `green` | Integer | Green component |
| `blue` | Integer | Blue component |

**Example:**
```javascript
Raylib.drawText("Hello World!", 100, 100, 30, 255, 255, 255);
```

### `Raylib.measureText(content, fontSize)`

Measures the horizontal width of a string using the specified font size.

**Returns:** Integer representing the text width in pixels.

**Example:**
```javascript
let width = Raylib.measureText("Hello World!", 30);
print(width);
```

### `Raylib.drawImage(imagePath, x, y, width, height)`

Loads an image and draws its texture at the specified position.

| Argument | Type | Description |
|---|---|---|
| `imagePath` | String | Path to the image |
| `x` | Integer | Horizontal position |
| `y` | Integer | Vertical position |
| `width` | Integer | Requested width |
| `height` | Integer | Requested height |

**Example:**
```javascript
Raylib.drawImage("assets/player.png", 100, 100, 64, 64);
```

**Current implementation note:** The extension currently draws the texture at its original dimensions. The supplied width and height are not yet used to scale the drawn texture. Images and textures are also loaded every time this function is called, without being unloaded. Avoid calling this repeatedly in a game loop until resource management is improved.

---

## Input

### `Raylib.isKeyDown(key)`

Checks whether a keyboard key is currently held down.

**Argument:** String containing a valid `KeyboardKey` enum name.

**Returns:** Boolean

**Example:**
```javascript
if (Raylib.isKeyDown("W")) {
    print("Moving forward");
}
```

### `Raylib.isKeyUp(key)`

Checks whether a keyboard key is currently released.

**Argument:** String containing a valid `KeyboardKey` enum name.

**Returns:** Boolean

**Example:**
```javascript
if (Raylib.isKeyUp("SPACE")) {
    print("Space is released");
}
```

The key name must match a valid Raylib `KeyboardKey` enum member.

### `Raylib.mouseButtonDown(mouseButton)`

Checks whether a mouse button is held down.

**Argument:** Integer representing a Raylib `MouseButton` value.

**Returns:** Boolean

### `Raylib.mouseButtonUp(mouseButton)`

Checks whether a mouse button is released.

**Argument:** Integer representing a Raylib `MouseButton` value.

**Returns:** Boolean

### `Raylib.getMouseX()`

Returns the mouse's horizontal position.

**Returns:** Integer

### `Raylib.getMouseY()`

Returns the mouse's vertical position.

**Returns:** Integer

**Example:**
```javascript
let mouseX = Raylib.getMouseX();
let mouseY = Raylib.getMouseY();

print(mouseX);
print(mouseY);
```

---

## Timing

### `Raylib.getFrameTime()`

Returns
