### fix flutter run issue

> Issue:

    FAILURE: Build failed with an exception.

    * Where:
    Script 'C:\Users\Manish\develop\flutter\packages\flutter_tools\gradle\app_plugin_loader.gradle' line: 9

    * What went wrong:
    A problem occurred evaluating script.
    > You are applying Flutter's app_plugin_loader Gradle plugin imperatively using the apply script method, which is not possible anymore. Migrate to applying Gradle plugins with the declarative plugins block: https://flutter.dev/to/flutter-gradle-plugin-apply

> Fix:

    The issue is clear. The settings.gradle uses the old 'apply from:' method to load the Flutter plugin loader. I need to migrate both settings.gradle and app/build.gradle to the new declarative plugins {} block format.

    Now update    app/build.gradle to use the declarative plugin syntax too (removing the old apply plugin: and apply from: lines):

    Now also update    build.gradle    (root) to remove the buildscript block since the plugins are now managed via pluginManagement in    settings.gradle:

    Also need to fix the    app/build.gradle    — the kotlin_version reference in the dependencies block needs updating since it's no longer in the root buildscript:

    The $kotlin_version reference will fail since we removed buildscript. Let me fix it by hardcoding the version:

    All three Gradle files have been updated. Here's a summary of the changes made:

    Fix Applied ✅
    The error required migrating from the old imperative apply from: method to the new declarative plugins {} block. Here's what changed across 3 files:


    android/settings.gradle
    Replaced the apply from: .../app_plugin_loader.gradle call with a pluginManagement {} block that uses includeBuild(...) to make the Flutter Gradle plugin available
    Added a declarative plugins {} block declaring dev.flutter.flutter-plugin-loader, com.android.application, and org.jetbrains.kotlin.android

    android/app/build.gradle
    Removed the old apply plugin: 'com.android.application', apply plugin: 'kotlin-android', and apply from: flutter.gradle lines
    Added a declarative plugins {} block at the top referencing the plugins by ID
    Removed the now-unused flutterRoot variable
    Hardcoded the Kotlin stdlib version (1.9.10) since $kotlin_version is no longer available as an ext property

    android/build.gradle
    Removed the entire buildscript {} block — this is no longer needed since plugin resolution is handled in

    settings.gradle
    's pluginManagement block
    Try running flutter run or flutter build apk again — the build should succeed now.
