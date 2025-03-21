## Getting Started
To get started contributing to this app you will need a few things first. Here are the steps to installing and using the application.


1. Install the latest version of [Node.js](https://nodejs.org/en).
1. Use text editor of your choice. I suggest [VSCode](https://code.visualstudio.com/). All examples moving forward will be shown on VSCode.
1. Fork the project and open it up in your editor of choice.
1. Open up the terminal by pressing ``ctrl + ` `` on **VS Code** and run the following commands.
    ```
    cd FlavaQuest
    npm install
    
    npx expo start
    ```
1. Install the [Expo Go app](https://expo.dev/go) on your iOS or Android phone and connect to the same wireless network as your computer.
1.  On Android, use the Expo Go app to scan the QR code from your terminal to open your project. On iOS, use the built-in QR code scanner of the default iOS Camera app.

Now that you have successfully run the app. Any changes you make on in the code will be reflected in the app.

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).