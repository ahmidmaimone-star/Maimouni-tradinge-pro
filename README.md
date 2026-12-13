name: Build Android APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
      - uses: android-actions/setup-android@v3
      - run: npm ci
      - run: |
          npm run build
          mkdir -p dist
          cp -r .vercel/output/static/* dist/ || true
          node scripts/prepare-mobile-index.mjs || true
      - run: npx cap sync android
      - working-directory: android
        run: chmod +x gradlew && ./gradlew assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: maimouni-trading-pro-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk