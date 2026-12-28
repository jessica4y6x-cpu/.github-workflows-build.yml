name: apk-only
on: workflow_dispatch
permissions:
  contents: write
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
      - run: gh release create build-${{ github.run_number }} app/build/outputs/apk/debug/app-debug.apk --title Jarvis
        env:
          GH_TOKEN: ${{ github.token }}
