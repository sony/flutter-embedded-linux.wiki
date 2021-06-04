Only when using [Weston desktop-shell](https://github.com/sony/flutter-embedded-linux/tree/master/examples/flutter-weston-desktop-shell), this page helps you.

Sets the following parameters when this embedder works as a desktop-shell on Weston. Sample file can be found [examples/config/weston.ini](https://github.com/sony/flutter-embedded-linux/blob/master/examples/config/weston.ini). See also `man weston.ini`.

## shell section
Specifies the path to the binary file to start as the shell when Weston starts.

| Field | Description |
| ------------- | ------------- |
| client | <path to the binary>/flutter-desktop-shell |

## extended section
An extended section for this embedder. The entries that can appear in this section are:

| Field | Description |
| ------------- | ------------- |
| show-cursor | Set whether to show mouse cursor (boolean) |
| flutter-project-path | Set an absolute path or relative path from the binary file to Flutter project path (string) |
