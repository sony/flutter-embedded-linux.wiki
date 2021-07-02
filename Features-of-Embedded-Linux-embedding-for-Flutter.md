![image](https://user-images.githubusercontent.com/62131389/124237712-c727af00-db52-11eb-954f-75865a3b602e.png)

- Flutter embedder optimized for embedded systems
- Both x64 architecture and Arm64 architecture support
- Lightweight than Flutter desktop for Linux (without X11 and GTK/GDK)
- Wayland, DRM (GBM or EGLStream) backends support
- Single full-screen or flexible-screen
- Keyboard, touch, mouse, clipboard support
- API compatibility with Flutter desktop for Windows
- External texture plugin (texture composition in Flutter) for media player, etc.
  - Based on Flutter desktop for Windows

## Communication APIs are provided by Flutter
Flutter provides communication APIs such as MethodChannel and EventChannel. These APIs are completely the same with Flutter desktop for Windows and GLFW.
![image](https://user-images.githubusercontent.com/62131389/124238041-25ed2880-db53-11eb-9d17-6de4e845db78.png)
