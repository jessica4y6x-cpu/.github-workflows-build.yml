name: apk-only
on: workflow_dispatch
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - run: bash gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: jarvis
          path: app/build/outputs/apk/debug/app-debug.apk
