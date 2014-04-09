Recording the steps here to get a development environment set up to work on the Mixpanel Android Library

1. Create a new project, in Android Studio. Call it whatever you want (e.g. MixpanelDev). It’s okay to leave the com.example package, we won’t be referring to it.
2. In the folder for your new project, rm -rf app.
3. If you see any Gradle sync errors, ignore for now.
4. Clone the `mixpanel-android` and `sample-mixpanel-android-application` repos in the folder of the new project. If you get a prompt about VCS roots, click ignore VCS root errors. You should end up with two folders, one named "mixpanel-android" and the other named "sample-android-mixpanel-integration"
5. Change the line in settings.gradle in the root of your Android Studio project to
   ```
   include ‘:mixpanel-android’, ‘:sample-android-mixpanel-integration’
   ```
6. Create a new branch for your development in `sample-mixpanel-android-application` so we don’t pollute master.
7. In the dependencies block in build.gradle for `sample-mixpanel-android-application`, comment out the existing line and add
   ```
   compile project(':mixpanel-android')
   ```
   This makes it refer to the `mixpanel-android` folder within your Android Studio project.
8. By this time, you should’ve seen a ‘Gradle files have changed...’ message above the code editor. It is safe to hit Sync Now.
9. You should see a `sample-android-mixpanel-integration` run configuration in the dropdown to the left of the Run button. You can delete the old app configuration if you want to.
10. Hitting the run button should launch the device / emulator chooser to run the sample Mixpanel Android application.