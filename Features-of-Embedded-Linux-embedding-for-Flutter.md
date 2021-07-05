- Flutter embedder optimized for Embedded Systems
  - Minimal dependent libraries
  - Lightweight than Flutter desktop for Linux (Not using X11 and GTK)
  - The main target of this embedder is Arm64 devices. We haven't confirmed in Arm 32bit (ARMv7, armhf) devices
- Display backend support
  - [Wayland](https://wayland.freedesktop.org/)
  - Direct rendering module ([DRM](https://en.wikipedia.org/wiki/Direct_Rendering_Manager))
    - Generic Buffer Management ([GBM](https://en.wikipedia.org/wiki/Mesa_(computer_graphics)))
    - [EGLStream](https://docs.nvidia.com/drive/drive_os_5.1.6.1L/nvvib_docs/index.html#page/DRIVE_OS_Linux_SDK_Development_Guide/Graphics/graphics_eglstream_user_guide.html) for NVIDIA devices
- Always single window fullscreen
  - You can choose always-fullscreen or flexible-screen (any size) only when using Wayland/X11 backend
- Keyboard, mouse and touch inputs support
- Equivalent quality to Flutter desktops
- API compatibility with Flutter desktop for Windows and GLFW
  - APIs such as MethodChannel and EventChannel are completely the same with them

![image](https://user-images.githubusercontent.com/62131389/124237712-c727af00-db52-11eb-954f-75865a3b602e.png)

## Communication APIs are provided by Flutter
Flutter provides communication APIs such as MethodChannel and EventChannel. These APIs are completely the same with Flutter desktop for Windows and GLFW.

### Basic APIs
- [MethodChannel](https://api.flutter.dev/flutter/services/MethodChannel-class.html)
- [EventChannel](https://api.flutter.dev/flutter/services/EventChannel/EventChannel.html)
- [BasicMessageChannel](https://api.flutter.dev/flutter/services/BasicMessageChannel-class.html)
- [BinaryMessenger](https://api.flutter.dev/flutter/services/BinaryMessenger-class.html)

### APIs for Plugins
- [PluginRegistrar](https://github.com/sony/flutter-embedded-linux/blob/master/src/flutter/shell/platform/common/client_wrapper/include/flutter/plugin_registrar.h)
- [TextureRegistrar](https://github.com/sony/flutter-embedded-linux/blob/master/src/flutter/shell/platform/common/client_wrapper/include/flutter/texture_registrar.h)

![image](https://user-images.githubusercontent.com/62131389/124238041-25ed2880-db53-11eb-9d17-6de4e845db78.png)
