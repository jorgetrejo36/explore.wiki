# Flutter Installation
Before any of the following ensure that Flutter is installed on your computer with the following link:

[Install Flutter](https://docs.flutter.dev/get-started/install)

Project created with version: 3.16.7-stable

**Notes:**

_MacOS_
* In step 3 when adding the flutter tool to your path make sure to go through the additional steps to add it permanently to your path so the flutter tool can be accessible in any terminal session

# VS Code Extensions
If using VS Code make sure to install the following VS Code extensions:
* [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter)
* [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code)

# Opening Realm Studio with iOS simulator
MacOS:
  1. Get an iOS simulator running
  2. To find the unique id of the device put this command into the terminal: `xcrun simctl list | egrep '(Booted)'`
  3. The result will look like this: `iPhone 15 (417D78EB-22B7-4D2C-A480-A18CBCAA1F66) (Booted)`
  4. The alphanumeric string separated with dashes is the id.

# Flutter DevTools
To use the DevTools Flutter offers in VSCode do the following:
1. Open the command pallete.
    * Mac: Cmd + Shift + P
    * Windows: Ctrl + Shift + P
2. Type "Flutter: Open DevTools"

From there you should be able to open windows for whichever DevTools you would like to use.