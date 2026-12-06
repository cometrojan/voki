# Voki

Content for the Voki speaking game (Android app). The app downloads `index.html` from this repository each time it starts, so updating this file updates every phone with the app.

- `index.html` - the whole game (sentences, missions, screens). Version is `APP_VER` inside the file.
- If the download fails, the app uses the last downloaded copy, then the copy built into the APK.
