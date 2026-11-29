name: APK Olustur
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Zip ac
        run: |
          ZIP=$(ls *.zip | head -1)
          mkdir game
          unzip -q "$ZIP" -d game
          if [ ! -f game/package.json ]; then
            D=$(dirname "$(find game -name package.json -not -path '*/node_modules/*' | head -1)")
            mv "$D"/* game/
          fi
      - name: Oyunu derle
        working-directory: game
        env:
          PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD: "1"
        run: |
          npm install
          npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: oyun-index-html
          path: game/dist/index.html
      - name: Android ekle
        working-directory: game
        run: |
          npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
          npx cap add android
          sed -i 's/<activity/<activity android:screenOrientation="sensorLandscape"/' android/app/src/main/AndroidManifest.xml
          npx cap sync android
      - name: APK derle
        working-directory: game/android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: balikci-apk
          path: game/android/app/build/outputs/apk/debug/app-debug.apk
