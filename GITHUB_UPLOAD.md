# Upload EV RAPTOR to GitHub

This archive contains the repository files for **EV RAPTOR MAKASSAR Smart EV Instrument**.

## Create a GitHub repository
1. Sign in to GitHub and choose **New repository**.
2. Use a repository name such as `ev-raptor-smart-ev-instrument`.
3. Choose Public or Private, then create the repository.
4. Extract this ZIP on your computer. Open the extracted `SmartEVInstrument` folder.
5. Upload the *contents* of that folder to the repository (not the ZIP file as source code), or use Git:

```bash
git init
git add .
git commit -m "Initial EV RAPTOR Android starter"
git branch -M main
git remote add origin https://github.com/USERNAME/ev-raptor-smart-ev-instrument.git
git push -u origin main
```

Replace `USERNAME` with your GitHub username.

## Open and build
Open the extracted folder in Android Studio with JDK 17 installed. Let Gradle sync complete. The project currently does not include a Gradle Wrapper, so use Android Studio's Gradle installation or add a wrapper from a trusted local Gradle installation before using `./gradlew` in CI.

## Current project status
This is a development starter, not a finished or safety-certified instrument. Bluetooth transports are scaffolding; protocol decoders and simultaneous device operation require testing against the actual JK/ANT BMS and FarDriver/VOTOL hardware. See `README.md` for detailed scope and limitations.
