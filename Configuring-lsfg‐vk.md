You can configure **lsfg-vk** with the graphical configurator **lsfg-vk-ui**, or manually by editing the configuration file. You may also use environment variables.

## Graphical configurator

If you installed **lsfg-vk-ui**, launch it from your application menu or by running `lsfg-vk-ui` in a terminal. The appearance may vary depending on your GTK theme.

First select or create a new **profile** on the left pane. The profile name is to match a game or application by its command name or executable. For a Proton/Wine app, specify the `.exe` file.

The profile name field is the third item in the right pane. You can manually set it, or you can choose the process picker GUI; the button right to the profile name lets you select a *running* process. It then sets an appropriate profile name. Make sure the game is running in the background.

Lossless.dll Path: If Lossless Scaling is installed in a non-default location, set the path at the top using the file picker.

Other game specific options are explained below.

> [!TIP]
> If ordinary matching of the profile name doesn't work, you can launch your game with `LSFG_PROCESS=<custom_name>`. Then match is done against `<custom_name>`.

##  Using the configuration file

**lsfg-vk** uses a [TOML](https://toml.io/en/) config file at `~/.config/lsfg-vk/conf.toml`. You can override the path with the `LSFG_CONFIG` environment variable. You may delete the configuration file and launch any Vulkan app to generate a new one.

The configuration is split in two parts, a global configuration and game-specific configurations:
### Global Settings

| Property  | Type    | Description                                                                                                                                                                                                                                                                              |
| --------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dll`     | path    | If you didn't install Lossless Scaling into traditional directories, you can override the path to the `Lossless.dll` file using this property.                                                                                                                                           |
| `no_fp16` | boolean | (develop branch only!) On some older NVIDIA cards, specifically the 1000-series and older, FP16 acceleration is known to be much *slower* than traditional FP32. If you are on one of those cards, set this property to true. DO NOT TOUCH ON AMD SYSTEMS OR YOU WILL SLASH PERFORMANCE. |

Typically this section looks like this:

    [global]
    no_fp16 = false

### Game-specific Settings

| Property                    | Type                                  | Description                                                                                                                                     |
| --------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `exe`                       | string                                | The executable name to match. This can be a fractional path to the executable, Windows executable (develop branch only!) or the command name. You can also match against the environment variable `LSFG_PROCESS`, as explained above. This field is the "profile" in the GUI.  |
| `multiplier`                | integer                               | The frame generation multiplier (e.g., 2, 3, 4). For example if it is 4, lsfg-vk inserts three synthesized frames. You can go as high as you want. Setting this value to 1 temporarily disables lsfg-vk.          |
| `performance_mode`          | boolean                               | Switches to a lighter frame generation model. This can massively improve performance (2x to 8x faster) with a slight quality loss.              |
| `flow_scale`                | float (0.25 to 1.0)                   | First note `performance_mode` is preferred to `flow_scale`. Try first `1.0` for this. It specifies the relative resolution of the internal image used for motion estimation. When this value is smaller, the required gpu work is smaller, with worse quality.
| `hdr_mode`                  | boolean                               | Switches the shaders to HDR mode (scRGB not supported). Only set this to `true` when using HDR.                                                 |
| `experimental_present_mode` | enum (`fifo`, `mailbox`, `immediate`) | Overrides the present mode without altering synchronization logic. Choose `fifo` unless you understand. Very experimental. (Note: `fifo` and `vsync` are the same thing.)             |

An example section is this. Notice the section name is common; for all apps it is `[[game]]`.

    [[game]]
    exe = "Borderlands.exe"
    multiplier = 2
    performance_mode = true
    flow_scale = 1.0
    hdr_mode = false
    experimental_present_mode = "fifo"

#### Finding the Correct `exe` Value

The `exe` property matches the end of the running program's path or its process name. The process name is not always the exact filename; it may be a variation (e.g. `MyGame`, `MyGame.exe`, `MyGame.ex`).

To find the process name, run the following script in a terminal while your game is running:

```bash
for pid in /proc/[0-9]*; do
    owner=$(stat -c %U "$pid" 2>/dev/null)
    if [[ "$owner" == "$USER" ]]; then
        if grep -qi 'vulkan' "$pid/maps" 2>/dev/null; then
            procname=$(cat "$pid/comm" 2>/dev/null)
            if [[ -n "$procname" ]]; then
                printf "PID %s: %s\n" "$(basename "$pid")" "$procname"
            fi
        fi
    fi
done
```

Alternatively, set any name you like and launch the game with `LSFG_PROCESS=<custom_name>`.

Please note that the development version of lsfg-vk allows you to specify the Windows executable directly, making the above script pointless.

## Actual FPS

What is the FPS you get? Suppose you set the FPS to 60 by the game option or by the environment variable `DXVK_FRAME_RATE=60`, and lsfg-vk's multiplier is 2. Then the final fps will be 120 (as long as the gpu and the monitor can support it.)

## Using environment variables

You may use these environment variables to enable **lsfg-vk** as well. Please note that launching a game with `LSFG_LEGACY=1` will fully disable the configuration system.

| Variable                         | Example Value                           | Description                                       |
|----------------------------------|-----------------------------------------|---------------------------------------------------|
| `LSFG_LEGACY`                    | `1`                                     | Use environment variables instead of config file  |
| `LSFG_DLL_PATH`                  | `/path/to/Lossless.dll`                 | Override Lossless.dll location                    |
| `LSFG_MULTIPLIER`                | `2`, `3`, `4`                           | FPS multiplier                                    |
| `LSFG_FLOW_SCALE`                | `1.0`                                   | Lower for better performance                      |
| `LSFG_PERFORMANCE_MODE`          | `1` or `0`                              | Enable fast frame generation                      |
| `LSFG_HDR_MODE`                  | `1`                                     | Enable HDR mode                                   |
| `LSFG_EXPERIMENTAL_PRESENT_MODE` | `fifo`, `vsync`, `mailbox`, `immediate` | Override present mode                             |

## How do I launch lsfg-vk?

All you do is the configuration above, and that's all.

On installation, lsfg-vk is registered as a "layer" of vulkan. It means when vulkan is used by an app, lsfg-vk is always inserted. In particular, lsfg-vk works for non-Steam games too.

When vulkan inserts lsfg-vk, it read the configuration file, and when the app matches the `exe` (or "profile" in GUI) it applies the configuration for that game.

When lsfg-vk starts for an app, it prints something like this:

    lsfg-vk: Loaded configuration for </full/path/to/exe>
      Multiplier: 2
      Flow Scale: 1
      Performance Mode: Enabled
      HDR Mode: Disabled
