## Mod-Loading Arguments

#### `--save-location`, `-s`
- default-value: ?
- required: False
- description: Sets the saving location of your cosmic-reach files.
- examples:
   1. `-s="path/to/location"`
   2. `--save-location="path/to/location"`

#### `--window-title`, `-wt`
- default-value: ?
- required: False
- description: Sets the title of the window to the provided string.
- examples:
   1. `-wt="Hello World"`
   2. `--window-title="Hello World"`

#### `--window-size`, `-ws`
- default-value: ?
- required: False
- description: Sets the size of the window to a provided size.
- examples:
   1. `-ws="800x600"`
   2. `--window-size="1920x1080"`

#### `--fullscreen`, `--maximized`, `-fs`, `-m`
- default-value: False
- required: False
- description: Sets window to fullscreen.
- examples:
   1. `-fs={true|false}`
   2. `--fullscreen={true|false}`
   3. `-m={true|false}`
   4. `--maximized={true|false}`

#### `--join-world`, `-js`
- default-value: ?
- required: False
- description: Makes you join a world when the game is loaded..
- examples:
   1. `-jw="New-World-1"`
   2. `--join-world="New-World"`