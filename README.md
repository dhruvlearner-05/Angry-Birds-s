# Angry BIrd 

A [libGDX](https://libgdx.com/) project generated with [gdx-liftoff](https://github.com/libgdx/gdx-liftoff).

This project was generated with a template including simple application launchers and an `ApplicationAdapter` extension that draws libGDX logo.

## Platforms

- `core`: Main module with the application logic shared by all platforms.
- `lwjgl3`: Primary desktop platform using LWJGL3; was called 'desktop' in older docs.
- `lwjgl2`: Legacy desktop platform using LWJGL2.

## Gradle

This project uses [Gradle](https://gradle.org/) to manage dependencies.
The Gradle wrapper was included, so you can run Gradle tasks using `gradlew.bat` or `./gradlew` commands.
Useful Gradle tasks and flags:

- `--continue`: when using this flag, errors will not stop the tasks from running.
- `--daemon`: thanks to this flag, Gradle daemon will be used to run chosen tasks.
- `--offline`: when using this flag, cached dependency archives will be used.
- `--refresh-dependencies`: this flag forces validation of all dependencies. Useful for snapshot versions.
- `build`: builds sources and archives of every project.
- `cleanEclipse`: removes Eclipse project data.
- `cleanIdea`: removes IntelliJ project data.
- `clean`: removes `build` folders, which store compiled classes and built archives.
- `eclipse`: generates Eclipse project data.
- `idea`: generates IntelliJ project data.
- `lwjgl2:jar`: builds application's runnable jar, which can be found at `lwjgl2/build/libs`.
- `lwjgl2:run`: starts the application.
- `lwjgl3:jar`: builds application's runnable jar, which can be found at `lwjgl3/build/libs`.
- `lwjgl3:run`: starts the application.
- `test`: runs unit tests (if any).

## Running Commands

1. Clone the repository:
 ```bash
https://github.com/karan23273/Project_Angry.git
 ```
2. Build the project:
```bash
./gradlew build
```
3. Run the desktop application
```bash
./gradlew lwjgl3:run
```

## OOPS Concept Applied
- Inheritance: 
  - The GameLauncher class extends the Game class from the libGDX framework, inheriting its properties and methods.  
- Class Relationships:
  - Association: The GameLauncher class has a relationship with various screen classes (MainGameScreen, PauseScreen, WonScreen, LoseScreen, etc.) as it manages the transitions between these screens.
  - Aggregation: The GameLauncher class contains instances of SpriteBatch and FitViewport, which are essential for rendering and viewport management.
- Encapsulation
  - The GameLauncher class encapsulates the batch and viewport fields.  
- Polymorphism
  - Each screen class (MainGameScreen, PauseScreen, WonScreen, LoseScreen, etc.) implements the Screen interface and provides its own implementation of the show, render, resize, pause, resume, hide, and dispose methods.  
- Interface
  - The Screen interface from the libGDX framework is implemented by all screen classes (MainGameScreen, PauseScreen, WonScreen, LoseScreen, etc.). This ensures that each screen class provides implementations for the methods defined in the Screen interface.  
- Abstraction
  - The Screen interface abstracts the common functionalities of different screens, allowing each screen class to provide specific implementations.
