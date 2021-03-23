SuperSize embeds a copy of IronPython to allow for advanced scripting of behaviour. It has access to .NET classes, including Windows Forms and the application's internals using the `clr` module.

However, to make it easier, a few helper functions were added to simplify things (and remove a lot of import statements and preamble).

.NET objects are usable as they are in C#. See example scripts for details.

# Functions

## set_size(rectangle)

Sets the window size. `rectangle` must be a [Rectangle] object.

If this function is not called at any point during a script, SuperSize will error out.

```python
# Python example
window_rect = rectangle(64, 64, 1024, 1024)
set_size(window_rect)
```

## alert(message)

Shows a message box with the passed `message`. `message` may be any object convertible to a string.

```python
# Python example
alert("Hello world!")
```

## get_screens() → [Screen]\[]

Returns a list of [Screen] objects.

```python
# Python example
screens = get_screens()
```

## get_all_screen_bounds() → [Rectangle]

Returns a bounding rectangle around all the screens.

```python
# Python example
bounding_box = get_all_screen_bounds()
```

## rectangle(x, y, width, height) → [Rectangle]

Creates a [Rectangle] object. `x`, `y`, `width` and `height` must be integers.

```python
# Python example
window_rect = rectangle(64, 48, 1024, 768)
window_rect.X       # => int(64)
window_rect.Y       # => int(84)
window_rect.Width   # => int(1024)
window_rect.Height  # => int(768)
```

## point(x, y) → [Point]

Creates a [Point] object. `x` and `y` must be integers.

```python
# Python example
center = point(64, 48)
center.X       # => int(64)
center.Y       # => int(84)
```

[Rectangle]: https://docs.microsoft.com/en-us/dotnet/api/system.drawing.rectangle?view=net-5.0
[Point]: https://docs.microsoft.com/en-us/dotnet/api/system.drawing.point?view=net-5.0
[Screen]:  https://github.com/thegreatrazz/SuperSize/blob/master/SuperSize/Model/Screen.cs