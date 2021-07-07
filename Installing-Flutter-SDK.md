```Shell
$ git clone https://github.com/flutter/flutter
$ sudo mv flutter /opt/
$ export PATH=$PATH:/opt/flutter/bin
$ flutter config --enable-linux-desktop
$ flutter doctor
```

Flutter SDK works on both x64 Linux hosts and Arm64 Linux hosts.

Please note that you must use **the same version (channel)** that you built the Flutter Engine for. You can also get the Engine version from `${path_to_flutter_sdk_install}/flutter/bin/internal/engine.version` of the Flutter SDK which you are currently using. I recommend that you use the latest version of the master channel for both the SDK and Flutter Engine. See also: [Building Flutter Engine](https://github.com/sony/flutter-embedded-linux/wiki/Building-Flutter-Engine-from-source)

## References
- [Desktop support for Flutter](https://flutter.dev/desktop)
- [Flutter SDK releases](https://flutter.dev/docs/development/tools/sdk/releases?tab=linux)
