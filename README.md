name: Build APK

# این فایل را در GitHub قرار دهید؛ بعد از هر آپلود، APK به‌صورت خودکار ساخته می‌شود.
# دو حالت پشتیبانی می‌شود:
#  1) کل پروژه در ریشهٔ مخزن باشد (settings.gradle.kts در ریشه)
#  2) فقط یک فایل ZIP از پروژه (مثلاً YahooLANMessenger.zip) در ریشهٔ مخزن آپلود شده باشد
on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Locate project
        id: loc
        run: |
          if [ -f settings.gradle.kts ]; then
            echo "dir=." >> "$GITHUB_OUTPUT"
          else
            Z=$(ls ./*.zip | head -n1)
            echo "Using $Z"
            mkdir -p _src
            unzip -q "$Z" -d _src
            D=$(dirname "$(find _src -name settings.gradle.kts | head -n1)")
            echo "dir=$D" >> "$GITHUB_OUTPUT"
          fi

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: android-actions/setup-android@v3

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Build debug APK
        working-directory: ${{ steps.loc.outputs.dir }}
        run: gradle :app:assembleDebug --no-daemon --stacktrace

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: YahooLANMessenger-APK
          path: ${{ steps.loc.outputs.dir }}/app/build/outputs/apk/debug/*.apk
