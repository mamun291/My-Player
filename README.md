# My-Player
name: .github/workflows/build.yml, build.yml
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: unzip -o MyPlayer.zip
      - run: gradle assembleDebug
        working-directory: MyPlayer
      - uses: actions/upload-artifact@v4
        with:
          name: MyPlayer-apk
          path: MyPlayer/app/build/outputs/apk/debug/app-debug.apk
