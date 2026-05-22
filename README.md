# Android Camera App 📸

A simple and modern Android camera application built with **Kotlin** and **CameraX** for real-time photo capture.

## Features ✨

- ✅ Real-time camera preview
- ✅ One-tap photo capture
- ✅ Automatic permission handling
- ✅ Photos saved to device gallery
- ✅ Modern Material Design UI
- ✅ Built with CameraX (recommended by Google)

## Project Structure 📁

```
Camera/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/camerapp/
│   │       │   └── MainActivity.kt          # Main camera activity
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml    # UI layout
│   │       │   └── values/
│   │       │       ├── strings.xml
│   │       │       ├── colors.xml
│   │       │       └── themes.xml
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts                     # Dependencies
├── .gitignore
└── README.md
```

## Requirements 📋

- Android SDK 24 or higher
- Android Studio Flamingo or later
- Kotlin 1.8+
- Gradle 8.0+

## Dependencies 📦

- **AndroidX Core** - Core Android functionality
- **CameraX** - Modern camera library
- **Material Design** - UI components
- **Lifecycle** - Lifecycle-aware components

## Setup Instructions 🚀

### 1. Clone the Repository
```bash
git clone https://github.com/vasilk222-max/Camera.git
cd Camera
```

### 2. Open in Android Studio
- Open Android Studio
- Select "Open an existing Android Studio project"
- Navigate to the Camera folder
- Click "Open"

### 3. Sync Gradle
- Wait for Gradle sync to complete
- If prompted, install recommended Android SDK components

### 4. Run the App
- Connect an Android device (API 24+) or start an emulator
- Click "Run" or press `Shift + F10`
- Grant camera and storage permissions when prompted

## Usage 📷

1. **Grant Permissions**: Allow camera and storage access when the app prompts
2. **View Preview**: The camera preview loads automatically
3. **Take Photos**: Tap the "CAPTURE" button to take a photo
4. **Find Photos**: Photos are saved in `Pictures/CameraApp` folder on your device

## Permissions 🔐

The app requires:
- `CAMERA` - To access device camera
- `WRITE_EXTERNAL_STORAGE` - To save photos to device storage

## Code Overview 💻

### MainActivity.kt
Handles:
- Camera initialization with CameraX
- Permission management
- Photo capture and saving
- Lifecycle management

### Key Methods
- `startCamera()` - Initializes camera preview and capture
- `takePhoto()` - Captures and saves image
- `allPermissionsGranted()` - Checks permission status

## Troubleshooting 🔧

**Camera won't start:**
- Check if permissions are granted in app settings
- Ensure your device has a working camera
- Try restarting the app

**Photos not saving:**
- Check storage permissions
- Ensure device has available storage space
- Check app files in Settings → Storage

**App crashes:**
- Make sure you're using Android API 24 or higher
- Update Gradle and Android Studio
- Clear cache: Build → Clean Project → Rebuild Project

## Future Enhancements 🎯

- [ ] Video recording capability
- [ ] Photo filters and effects
- [ ] Gallery view for captured photos
- [ ] Self-timer functionality
- [ ] Multiple camera support (front/back)
- [ ] Photo editing features
- [ ] Dark mode optimization

## License 📄

This project is open source and available under the MIT License.

## Contributing 🤝

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## Support 💬

For questions or issues, please create a GitHub issue in this repository.

---

**Happy Coding! 🎉**
