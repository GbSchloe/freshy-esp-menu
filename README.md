Freshy ESP Menu - Fabric 1.21.4 (Client-only)
============================================

What's included:
- Java source (client-only) with a keybind (Ctrl+T) to open the Freshy ESP Menu screen.
- A simple UI showing a diagram preview and configurable color/font/distance toggles.
- A HUD renderer that draws a simple name+distance and an outline box for each player in the client world.
- Default config at config/freshy-esp.json.

How to build (two options):
1) If the project includes a Gradle wrapper (not included here), run:
    ./gradlew build    (Linux/macOS)
    gradlew.bat build  (Windows)

2) If you don't have the wrapper, install Gradle (or use your system Gradle) and run:
    gradle build

After successful build, the compiled jar will be in:
    build/libs/freshy-esp-menu-1.0.0.jar

Install:
- Drop the JAR into your .minecraft/mods/ folder and run Minecraft with Fabric Loader for 1.21.4.
- This mod is client-only and intended for single-player / LAN use.

Notes:
- This is a starter project and demo. You can expand the UI, color pickers, and rendering code.
- If you want, I can add a GitHub Actions workflow to auto-build the jar.
