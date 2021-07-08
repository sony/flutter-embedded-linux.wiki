```Shell
$ git clone https://github.com/flutter/flutter
$ sudo mv flutter /opt/
$ export PATH=$PATH:/opt/flutter/bin
$ flutter config --enable-linux-desktop
$ flutter doctor
```

Flutter SDK works on both x64 Linux hosts and Arm64 Linux hosts.

Please note that you must use **the same version/channel** that you built the Flutter Engine for. You can also get the Engine version from `${path_to_flutter_sdk_install}/flutter/bin/internal/engine.version` of the Flutter SDK which you are currently using. I recommend that you use the latest version of the master channel for both the SDK and Flutter Engine. See also: [Building Flutter Engine](https://github.com/sony/flutter-embedded-linux/wiki/Building-Flutter-Engine-from-source)

## Use a specific Flutter SDK version
Download a specific version you want to use from https://flutter.dev/docs/development/tools/sdk/releases?tab=linux

#### e.g. 2.3.0-24.1.pre
```
$ wget https://storage.googleapis.com/flutter_infra_release/releases/beta/linux/flutter_linux_2.3.0-24.1.pre-beta.tar.xz
$ tar xvf flutter_linux_2.3.0-24.1.pre-beta.tar.xz
$ sudo mv flutter /opt/
$ export PATH=$PATH:/opt/flutter/bin
$ flutter config --enable-linux-desktop
$ flutter doctor
```

## How to change the current channel to a specific channel
```Shell
# change current channel to beta channel
$ flutter channel beta
$ flutter upgrade
```

## References
- [Desktop support for Flutter](https://flutter.dev/desktop)
- [Flutter SDK releases](https://flutter.dev/docs/development/tools/sdk/releases?tab=linux)
