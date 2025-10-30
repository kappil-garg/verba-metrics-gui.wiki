# Installation and Setup

This guide explains how to install and run Verba Metrics GUI, whether you prefer using the prebuilt JAR release or building the application from source. It also includes optional setup tips to streamline your workflow or create a native installer.

---

## Requirements

Before you begin, ensure the following prerequisites are met:
- Java 21 (JDK 21)
- Windows/macOS/Linux
- Internet access for first build

> **💡 Tip:** Verify your Java version using java -version.

---

## Install Options

### Option 1: Run from released JAR

This is the quickest way to get started using the prebuilt application JAR.
  - `java -jar verba-metrics-gui-<version>.jar`

The application window will open, loading all core services (Spring Boot + Swing UI) automatically.

### Option 2: Build from source

For developers who wish to inspect, modify, or extend the codebase.
  - Windows: `./gradlew.bat clean bootJar`
  - macOS/Linux: `./gradlew clean bootJar`

Once built, run the generated JAR: 
  - `java -jar build/libs/verba-metrics-gui-<version>.jar`

> The Gradle build will package both backend (Spring Boot) and frontend (Swing UI) components into a single executable JAR.

---

## Optional

### Windows Launcher Script

- To simplify startup, create a `run.bat` file in the same folder as the JAR:

```
@echo off
java -jar "%~dp0verba-metrics-gui-<version>.jar"
```

### Create a Native Windows Installer (jpackage)

- If you want a native .exe installer for easy distribution, use the jpackage tool (included with JDK 14+):

```
jpackage --type exe \
  --name VerbaMetricsGUI \
  --input build/libs \
  --main-jar verba-metrics-gui-<version>.jar \
  --main-class com.kapil.verbametrics.VerbaMetricsGuiApplication \
  --app-version <version>
```

This will create a Windows installer with app icons and metadata, making installation and uninstallation simple.

> ⚙️ For macOS and Linux, jpackage also supports .dmg and .deb output types.

---

## Next Steps

Once installed, continue to the [User Guide](https://github.com/kappil-garg/verba-metrics-gui/wiki/02-User-Guide)
 for an overview of available features, text analysis workflows, and example datasets.

---
