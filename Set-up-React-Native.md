### Create a React Native app (with `create-react-native-app` or `Expo XDE`)
ref: https://facebook.github.io/react-native/docs/getting-started.html -> `Quick Start`

  > A preferred way over the `react-native` command.
  >
  > You can use your own device to check your app.
  >
  > Use [`Expo XDE`](https://docs.expo.io/versions/v28.0.0/guides/up-and-running.html) or the following command. Here's the [difference](https://docs.expo.io/versions/latest/workflow/create-react-native-app).
  ```
  $ app_name='<your_app_name>'

  $ create-react-native-app $app_name
  ```
  ```
  # Available commands
  yarn start
    Starts the development server so you can open your app in the Expo
    app on your phone.

  yarn run ios
    (Mac only, requires Xcode)
    Starts the development server and loads your app in an iOS simulator.

  yarn run android
    (Requires Android build tools)
    Starts the development server and loads your app on a connected Android
    device or emulator.

  yarn test
    Starts the test runner.

  yarn run eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!
  ```

---

### Create a React Native app (with `react-native`)
ref: https://facebook.github.io/react-native/docs/getting-started.html -> `Building Projects with Native Code`

#### Required software
- xcode (The latest one)
- [homebrew](https://brew.sh/)
- node/npm
  ```
  $ brew install node
  ```
- watchman
  ```
  $ brew install watchman
  ```
- react-native-cli
  ```
  $ npm install -g react-native-cli
  ```

#### Commands
  ```
  $ app_name='<your_app_name>'

  $ react-native init ${app_name}

  $ cd ${app_name}

  $ git init

  $ git commit --allow-empty -m "Initial commit"

  $ git add .

  $ git commit -m 'Add default react-native'

  $ npm install

  $ git add .

  $ git commit -m 'Run npm install'
  ```
  - Setup eslint
  - Install redux if needed
  ```
  $ npm install —save redux react-redux
  ```
  - Initial setup
  ```
  $ rm App.js

  $ mkdir -p src/components

  $ vi src/App.js
  ```
  - Install firebase if needed
  ```
  $ npm install --save firebase
  # https://www.udemy.com/the-complete-react-native-and-redux-course/learn/v4/t/lecture/5870356?start=0 2:40
  ```

  - To run your app on iOS:
  ```
   cd <react_native_dir>
   react-native run-ios
   - or -
   Open ios/react_native_udemy.xcodeproj in Xcode
   Hit the Run button
  ```
  - To run your app on Android:
  ```
   cd <react_native_dir>
   Have an Android emulator running (quickest way to get started), or a device connected
   react-native run-android

   Or you can use Genymotion.
  ```
