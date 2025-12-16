These are instructions for setting up the environment for the mobile Wi-Fi and cellular performance monitoring application. This guide is intended for people who are new to Android Studio, new developers joining the project, and for future maintainers who need to run and test the application locally. This would have been very useful for Team 43 when starting to modify the Aware App.

---

## Prerequisites

Before setting up the project, ensure the following tools and dependencies are installed:

* **Operating System**: Windows, macOS, or Linux
* **Java**: Version compatible with Android development
* **Android Studio**: Latest stable release recommended
* **Android SDK**: Installed through Android Studio
* **Git**: For version control and repository access
* **Internet Connection**: Required for dependency downloads and backend communication

---

## Repository Setup

1. Clone the project repository from GitHub:

   ```
   git clone [<repository-url>](https://github.com/awareframework/aware-client)
   ```
2. Open Android Studio.
3. Select Open an existing project and navigate to the cloned repository.
4. Allow Android Studio to sync Gradle dependencies. This may take several minutes on first launch.

If Gradle sync fails, check that your Android SDK and JDK paths are configured correctly in Android Studio settings.

---

## Project Structure Overview

After opening the project, you will see several directories that make up the mobile application:

* **app/** – Main application module containing UI components, services, and logic
* **gradle/** – Gradle wrapper and build configuration
* **build.gradle files** – Project and module-level build settings
* **AndroidManifest.xml** – Declares app components and permissions

Understanding this structure is not required to run the app, but it helps when navigating the codebase for development.

---

## Configuration and Permissions

The application requires certain permissions to function correctly, including access to network state and background execution. These permissions are declared in the Android manifest and may prompt the user at runtime. Developers should ensure that:

* Required permissions are granted on the test device
* Battery optimization settings do not prevent background services from running

Some configuration values (such as API endpoints or feature flags) may be defined in the configuration file or build variables. These should be reviewed and updated as needed for local development or testing environments.

---

## Building and Running the App

To build and run the application:

1. Select a target device (emulator or physical Android device) in Android Studio.
2. Click Run or use the shortcut provided by the IDE.
3. Wait for the app to compile and install on the selected device.

Once launched, the app should display the initial screen and be ready for user interaction.

---

## Backend Connectivity

Some app features depend on communication with backend services. Ensure that:

* The backend service is running and accessible
* Network access is available on the test device
* Authentication credentials or tokens (if required) are configured correctly

If the backend is unavailable, the app may still launch but certain features such as data upload may be limited.

---

## Common Issues and Troubleshooting

**Gradle Sync Fails**

* Verify Android SDK installation
* Confirm compatible JDK version
* Restart Android Studio and retry sync

**App Installs but Crashes on Launch**

* Check Logcat output for missing permissions or runtime errors
* Ensure required permissions are granted

**Background Monitoring Not Working**

* Disable battery optimization for the app on the test device
* Verify background execution permissions
