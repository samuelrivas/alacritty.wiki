## Table of Contents

   * [Syntax documentation](#syntax-documentation)
   * [How to create a mapping](#how-to-create-a-mapping)
      * [The virtual_keycode is None](#the-virtual_keycode-is-none)

## Syntax documentation

While this includes some helpful examples and tips for changing keyboard mappings in Alacritty, the full syntax is documented in [the configuration manpage](https://github.com/alacritty/alacritty/blob/master/extra/man/alacritty.5.scd).

## How to create a mapping

1. Follow the installation guide to set up `alacritty`
2. Run `alacritty` using `alacritty --print-events` (use `./target/release/osx/Alacritty.app/Contents/MacOS/alacritty` on Mac OS)

At this point, Alacritty should log events pairs like this:

```
glutin event: WindowEvent { window_id: WindowId(Id(140237741461568)), event: KeyboardInput { device_id: DeviceId(DeviceId), input: KeyboardInput { scancode: 33, state: Pressed, virtual_keycode: Some(LBracket), modifiers: ModifiersState { shift: false, ctrl: false, alt: true, logo: false } } } }
glutin event: WindowEvent { window_id: WindowId(Id(140237741461568)), event: ReceivedCharacter('[') }
```

We're interested in:

- The value between the brackets of `Some`, which is the one to use in the key property of the mapping
- The boolean properties in `ModifiersState`, which indicate which modifiers to add in the mods property of the mapping (these can be concatenated using the `|` character)

The value for the `chars` property of each entry in `key_bindings:` can be any
text string and supports unicode (`\UNNNNNNNN`) escapes:

```toml
[keyboard]
bindings = [
  # Insert the `[` character
  { key = "LBracket", mods = "Alt", chars = "[" },
  # Send the Ctrl+C control using its hex value...
  { key = "T", mods = "Control|Shift", chars = "\U00000003" }
]
```

### The `virtual_keycode` is `None`

If Alacritty is not able to find the correct keycode for the pressed key, it might be `None`. However, it's still possible to map the key yourself by using its scancode.

The scancode is also printed in the output of `--print-events` and can be used directly in the `key` field of a mapping:

```toml
  { key = "33", mods = "Alt", chars = "[" }
```
