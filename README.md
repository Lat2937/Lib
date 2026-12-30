<div align="center">

# AT HUB

**A simple, clean UI library for Roblox (made by Claude).**
</div>

---

## Features

- Loading animation
- Draggable window that scales down on small screens
- Minimise to a floating button, or close
- Mouse and touch support
- Player avatar card

---

## Installation

```lua
local atHub = loadstring(game:HttpGet('https://raw.githubusercontent.com/Lat2937/Lib/refs/heads/main/At%20Hub', true))()
```

---

## Getting Started

### Create a Window

```lua
local win = atHub:Window("AT HUB")
```

The loading animation plays when the first window is created.

---

### Add a Tab

```lua
local tab = win:Tab("Main")
```

Elements go inside tabs. The first tab opens by default.

---

## Elements

### Label

```lua
local label = tab:Label("Hello")
label.Text = "Updated text"
```

### Button

```lua
tab:Button("Click me", function()
	print("Hello world")
end)
```

### Toggle

```lua
tab:Toggle("Toggle", function(on)
	print(on) -- true or false
end)
```

### Slider

```lua
-- name, min, max, callback, default (optional)
tab:Slider("Volume", 0, 100, function(value)
	print(value) -- whole number
end, 50)
```

### Dropdown

```lua
tab:Dropdown("Colour", { "Red", "Green", "Blue" }, function(choice)
	print("Selected:", choice)
end)
```

### Notification

```lua
-- message, seconds (optional, default 3)
win:Notify("Saved!", 3)
```

---

## Window Controls

| Action | How |
| --- | --- |
| Move | Drag the title bar |
| Minimise | Tap **—** |
| Reopen | Tap the **AT** button |
| Show or hide | Press **RightShift** |
| Close | Tap **✕** |
