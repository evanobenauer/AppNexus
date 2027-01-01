<div align="center">
  <img src="img/LOGO.png" alt="AppNexus logo" width="360">

  <h1>AppNexus</h1>
  <p><strong>A reusable Java application library for interactive desktop software.</strong></p>

  <a href="https://jitpack.io/#evanobenauer/AppNexus"><img src="https://jitpack.io/v/evanobenauer/AppNexus.svg" alt="JitPack"></a>
  <img src="https://img.shields.io/badge/Java-21-orange" alt="Java 21">
  <img src="https://img.shields.io/badge/LWJGL-3.3.1-blue" alt="LWJGL 3.3.1">
  <img src="https://img.shields.io/badge/OpenGL-Rendering-5586A4" alt="OpenGL">
  <img src="https://img.shields.io/badge/Build-Gradle-02303A" alt="Gradle">
</div>

## Overview

**AppNexus** is a Java application library built on OpenGL and the Lightweight Java Game Library (LWJGL). It provides a reusable foundation for creating desktop applications, including simulations, video games, editors, visualization tools, and statistical software.

Instead of implementing window management, rendering, input handling, and user interface components from scratch for each project, developers can build on a shared set of object-oriented abstractions. AppNexus combines an application lifecycle with composable graphical elements, interactive widgets, scene managers, and general-purpose utilities.

The library was developed by [Evan Obenauer](https://github.com/evanobenauer) to serve as a common foundation for Java desktop projects.

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Window](#window)
- [Scene](#scene)
- [Elements](#elements)
- [Widgets](#widgets)
- [Managers and Handlers](#managers-and-handlers)
- [Rendering](#rendering)
- [Utilities](#utilities)
- [Building from Source](#building-from-source)
- [Project Status](#project-status)

## Features

| Area | Capabilities |
| --- | --- |
| Window management | GLFW window creation, position and dimensions, UI scaling, FPS and TPS settings, VSync and antialiasing configuration |
| Application lifecycle | Separate rendering and update loops, scene switching, and scene transitions |
| Rendering | OpenGL-based 2D rendering, polygons, lines, text, fonts and transparency |
| User interface | Buttons, joysticks, progress bars, sidebars, toggles, sliders, dropdown menus and text input |
| Input and interaction | Keyboard, mouse click and scroll callbacks, hover handling, and element-level interaction |
| Scene management | Debug, notification and tooltip managers, plus support for custom managers |
| Mathematics | Vectors, angles and general mathematical utilities |
| Data and configuration | CSV files, list/map-based CSV representations, settings and containers |
| Timing and actions | Tick-rate monitoring, action/event utilities and queued collection operations |

## Getting Started

### Requirements

- **Java Development Kit (JDK) 21** — the version configured for the JitPack build.
- **Gradle** — the repository includes the Gradle Wrapper.
- A desktop environment and an OpenGL-capable graphics driver.
- LWJGL **3.3.1** with native libraries appropriate for the target operating system. The current repository configuration uses Windows natives.

### Add AppNexus to a Gradle project

AppNexus is configured for distribution through [JitPack](https://jitpack.io/#evanobenauer/AppNexus). Add Maven Central and JitPack to your application's `build.gradle`, and choose an available AppNexus commit or release from the JitPack project page.

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

def appnexusVersion = 'b7c9519dd0aed76da8c6c845fd870f2bd18a44a6'
def lwjglVersion = '3.3.1'
def lwjglNatives = 'natives-windows'

dependencies {
    implementation "com.github.evanobenauer:AppNexus:$appnexusVersion"

    implementation platform("org.lwjgl:lwjgl-bom:$lwjglVersion")

    // Core modules for the window and OpenGL rendering example.
    implementation "org.lwjgl:lwjgl"
    implementation "org.lwjgl:lwjgl-glfw"
    implementation "org.lwjgl:lwjgl-opengl"

    runtimeOnly "org.lwjgl:lwjgl::$lwjglNatives"
    runtimeOnly "org.lwjgl:lwjgl-glfw::$lwjglNatives"
    runtimeOnly "org.lwjgl:lwjgl-opengl::$lwjglNatives"
}
```

The version above identifies a repository commit, not a published release. Confirm its availability in JitPack before using it. The example shows a core dependency configuration; for the full module list used by the library, refer to [build.gradle](build.gradle). Include any additional LWJGL modules and matching natives required by your application.

For platforms other than Windows, select the appropriate native classifiers. Compatibility with other operating systems should be verified independently.

## Quick Start

The following example initializes a window, creates a scene, adds a rectangle and a text element, then starts the application's update and rendering loops.

```java
import com.ejo.ui.Scene;
import com.ejo.ui.Window;
import com.ejo.ui.element.Text;
import com.ejo.ui.element.polygon.Rectangle;
import com.ejo.util.math.Vector;

import java.awt.Color;
import java.awt.Font;

public class Main {
    public static void main(String[] args) {
        // Create the starting scene and initialize the OpenGL window.
        Scene scene = new Scene("Main Scene") {};

        Window window = new Window(
                "My AppNexus Application",
                new Vector(800, 600),
                scene
        ).init();

        // Configure the application before starting its loops.
        window.setMaxFPS(60)
              .setMaxTPS(60);

        // Create graphical elements after initializing the window.
        Rectangle rectangle = new Rectangle(
                scene,
                new Vector(100, 100),
                new Vector(300, 120),
                new Color(45, 110, 210)
        );

        Text label = new Text(
                scene,
                new Vector(120, 140),
                "Hello, AppNexus!",
                new Font("SansSerif", Font.BOLD, 24),
                Color.WHITE,
                Text.Type.STATIC
        );

        scene.addElements(rectangle, label);

        // Start the tick thread before entering the main render loop.
        window.startThreadTickLoop();
        window.runMainRenderLoop();
    }
}
```

The main render loop runs until the window is closed. Initialize the window before constructing text or other resources that require a valid OpenGL context.

## Architecture

AppNexus organizes an application around a window, its active scene, and the elements and managers that make up that scene.

```mermaid
flowchart TD
    A[Java Application] --> W[Window]
    W --> S[Active Scene]
    W --> R[Main Render Loop]
    W --> T[Tick Thread]
    W --> I[GLFW Input Callbacks]
    R --> S
    T --> S
    I --> S
    S --> E[Drawable Elements]
    S --> M[Scene Managers]
    E --> P[Polygons and Text]
    E --> G[Interactive Widgets]
    E --> O[Other Elements]
    U[General Utilities] -.-> S
    U -.-> E
    R --> GL[OpenGL]
```

The source code is divided into two principal packages:

```text
src/main/java/com/ejo/
├── ui/
│   ├── Window.java
│   ├── Scene.java
│   ├── element/
│   │   ├── base/
│   │   ├── polygon/
│   │   └── widget/
│   │       └── settingwidget/
│   ├── handler/
│   ├── manager/
│   └── render/
└── util/
    ├── action/
    ├── event/
    ├── file/
    ├── input/
    ├── lists/
    ├── math/
    ├── misc/
    ├── setting/
    └── time/
```

The `ui` package handles graphical application behavior. The `util` package contains reusable capabilities that can support both graphical and non-graphical application logic.

## Window

[Window.java](src/main/java/com/ejo/ui/Window.java) wraps the native GLFW window and provides an object-oriented API for window creation, configuration and application execution.

### Lifecycle

1. Construct a `Window` with a title, size and starting scene.
2. Configure antialiasing with `initAntiAliasingLevel(int)`, if desired, before initialization.
3. Call `init()` to initialize GLFW, create the window and establish its OpenGL context.
4. Add scene elements and configure the window.
5. Call `startThreadTickLoop()` to start the application update thread.
6. Call `runMainRenderLoop()` on the main thread to begin rendering.

### Common methods

| Method | Purpose |
| --- | --- |
| `init()` | Initialize the native window and graphics context |
| `setTitle(String)` | Change the window title |
| `setSize(Vector)` | Set the window dimensions |
| `setPos(Vector)` | Set the window position |
| `setMaxFPS(int)` | Configure the maximum rendering rate when VSync is disabled |
| `setMaxTPS(int)` | Configure the maximum update rate |
| `setUIScale(double)` | Change the UI scale |
| `setVSync(boolean)` | Configure the GLFW swap interval |
| `setScene(Scene)` | Replace the active scene |
| `setSceneTransitioned(Scene)` | Change scenes through the transition handler |
| `getFPS()` / `getTPS()` | Read measured frame and tick rates |
| `getMousePos()` | Read the mouse position in scaled UI coordinates |

The default maximum frame and update rates are both 60. The `STANDARD` performance mode polls GLFW events, while `ECONOMIC` waits for events. The latter is useful to explore for applications that do not need continuous redraws.

Antialiasing is configured before window creation; changing VSync during execution has a documented implementation caveat. Configure timing and rendering options before starting the loops.

## Scene

[Scene.java](src/main/java/com/ejo/ui/Scene.java) is the base abstraction for a screen or workspace within an application. A scene maintains collections for drawable, hoverable, tickable, interactable and animatable elements.

A custom scene can override lifecycle methods to implement application-specific behavior.

```java
import com.ejo.ui.Scene;
import com.ejo.util.math.Vector;

public class SimulationScene extends Scene {
    public SimulationScene() {
        super("Simulation");
    }

    @Override
    public void tick() {
        // Update simulation state here.
        super.tick();
    }

    @Override
    public void draw() {
        // Render registered elements.
        super.draw();
    }

    @Override
    public void onMouseScroll(double scroll, Vector mousePos) {
        // Add custom scroll behavior here.
        super.onMouseScroll(scroll, mousePos);
    }
}
```

Call the superclass implementations when overriding lifecycle methods if you want the scene's registered elements to retain their normal behavior.

### Managing elements

```java
scene.addElements(rectangle, label);

// Queue changes for later processing when modifying active collections.
scene.removeElement(rectangle, true);
scene.addElement(rectangle, true);
```

Scene registration determines which lifecycle operations an element participates in based on its interfaces. Queued operations are useful for avoiding immediate structural modifications during iteration; because rendering and ticking run separately, application-specific shared state should still be handled with appropriate synchronization.

## Elements

The [element package](src/main/java/com/ejo/ui/element) contains reusable objects that can be added to a scene.

| Element | Description |
| --- | --- |
| `DrawableElement` | Base class for graphical scene elements |
| `Rectangle` | Rectangular polygon |
| `RoundedRectangle` | Rectangle with rounded corners |
| `Circle` | Circular element |
| `RegularPolygon` | Polygon with regular geometry |
| `ConvexPolygon` | General convex polygon |
| `Line` | Line geometry, including multi-point lines |
| `Text` | Text display with static and dynamic rendering modes |
| `ProgressBar` | Visual progress and value display |
| `SideBar` | Sidebar interface element |
| `PhysicsObject` | A physics-oriented object with a graphical representation |

The [base package](src/main/java/com/ejo/ui/element/base) defines behavior interfaces, including `Drawable`, `Tickable`, `Interactable`, `Hoverable`, `Animatable`, and `Descriptable`. These abstractions allow elements to implement the behavior they need rather than requiring every element to support every lifecycle operation.

## Widgets

The [widget package](src/main/java/com/ejo/ui/element/widget) provides interactive components for constructing custom user interfaces.

| Widget | Purpose |
| --- | --- |
| `Button` | Trigger an application action |
| `Joystick` | Provide directional control |
| `Toggle` | Switch between two states |
| `Slider` | Adjust a value within a range |
| `TextInput` | Accept textual input |
| `Cycle` | Cycle through predefined choices |
| `DropDown` | Select from a list of options |
| `SettingWidget` | Base abstraction for setting-oriented controls |

The setting-oriented components are organized in the [settingwidget package](src/main/java/com/ejo/ui/element/widget/settingwidget). They are useful for building application preferences, simulation controls, parameter editors and other interactive tools.

### Widget Gallery

The screenshots below were captured from a Java desktop demo running AppNexus with LWJGL and OpenGL. The gallery uses the framework's own widgets, shapes, and text elements to compose an example interface.

![AppNexus toggle, slider, and progress bar widgets](img/widgets-settings.png)

*Settings and value controls: enabled and disabled toggles, a slider, and a progress bar.*

![AppNexus button and joystick widgets](img/widgets-controls.png)

*Action and directional controls: buttons and a joystick.*

The colors, layout, and separate text labels are configured by the demo; the controls themselves are rendered by AppNexus.


## Managers and Handlers

### Scene managers

[Scene managers](src/main/java/com/ejo/ui/manager) participate in the active scene's rendering, input and update lifecycle.

| Manager | Responsibility |
| --- | --- |
| `SceneManager` | Base abstraction for scene-level behavior |
| `DebugManager` | Debug-related functionality; registered by default in each scene |
| `NotificationManager` | Display application notifications |
| `TooltipManager` | Display descriptive tooltips |

Use `scene.addSceneManagers(...)` to register additional managers.

### Handlers

The [handler package](src/main/java/com/ejo/ui/handler) contains:

- **`MouseHoveredHandler`** — coordinates mouse-hovered element tracking.
- **`SceneTransitionHandler`** — manages transitions between scenes, including a fade effect.

## Rendering

The [render package](src/main/java/com/ejo/ui/render) contains the rendering utilities used by graphical components:

- **`GLUtil`** — helper methods for OpenGL drawing and transformation operations.
- **`FontRenderer`** — font rendering support used by text elements.

AppNexus configures an orthographic 2D projection for its scene rendering, with the origin at the top-left of the window and positive Y directed downward. Its rendering pipeline enables alpha blending, draws the active scene and associated managers, then swaps the GLFW buffers.

## Utilities

AppNexus also includes a collection of reusable utilities that are independent of individual widgets.

| Package | Purpose and representative classes |
| --- | --- |
| [`math`](src/main/java/com/ejo/util/math) | Vector and angle operations, `Vector`, `Angle`, `MathUtil` |
| [`file`](src/main/java/com/ejo/util/file) | CSV and file handling, `FileCSV`, `FileCSVList`, `FileCSVMap`, `CSVUtil`, `FileUtil` |
| [`setting`](src/main/java/com/ejo/util/setting) | Application settings and values, `Setting`, `SettingManager`, `Container` |
| [`lists`](src/main/java/com/ejo/util/lists) | Collection utilities, including `QueueableArrayList` |
| [`time`](src/main/java/com/ejo/util/time) | Timing utilities, including `TickRateLogger` |
| [`input`](src/main/java/com/ejo/util/input) | Input-related helpers |
| [`action`](src/main/java/com/ejo/util/action) | Action-oriented utilities |
| [`event`](src/main/java/com/ejo/util/event) | Event-oriented utilities |
| [`misc`](src/main/java/com/ejo/util/misc) | General helpers, including image and thread utilities |

### Vectors

The library uses its own `Vector` class for common two-dimensional geometry such as positions, sizes and mouse coordinates.

```java
Vector position = new Vector(100, 200);
Vector scaled = position.getMultiplied(2.0);

System.out.println(position.getX());
System.out.println(position.getY());
System.out.println(scaled.getMagnitude());
```

## Building from Source

Clone the repository:

```bash
git clone https://github.com/evanobenauer/AppNexus.git
cd AppNexus
```

With JDK 21 installed, build using the Gradle Wrapper:

**Windows**

```powershell
.\gradlew.bat build
```

**Linux / macOS**

```bash
./gradlew build
```

The current build configuration targets Windows natives. Adjust the LWJGL native configuration when building or running desktop applications on another platform.

The project uses Gradle's Java and Maven Publish plugins. The artifact is configured with group `com.ejo`, artifact name `AppNexus`, and version `1.0.0` in [gradle.properties](gradle.properties). This local publication metadata is distinct from the commit or tag used to resolve the library through JitPack.

## Project Status

AppNexus is a personal Java library intended to provide a reusable foundation for a wide range of applications. Its APIs and implementation may evolve over time. The repository source is the definitive reference for constructor signatures, available methods and implementation details.

Potential areas for further development include expanded examples, automated tests, additional API documentation and verification across more desktop platforms.

## Built With

- [Java](https://www.java.com/) — application language
- [LWJGL](https://www.lwjgl.org/) — access to native graphics and windowing APIs
- [OpenGL](https://www.opengl.org/) — graphical rendering
- [GLFW](https://www.glfw.org/) — window and input management
- [Gradle](https://gradle.org/) — build and dependency management
- [JitPack](https://jitpack.io/) — repository-based dependency distribution

## Author

**Evan Obenauer**

[GitHub Profile](https://github.com/evanobenauer) · [AppNexus Repository](https://github.com/evanobenauer/AppNexus)
