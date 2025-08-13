condeco-cli supports logging in with a token. The following steps describe how to acquire a token using an Android Emulator.

### Create an Android Virtual Device
1. On the PC, Install Android Studio
1. Run Android Studio, More Actions → Virtual Device Manager
1. Create a new device (any modern one without Google Play, because that makes it difficult to inspect traffic)
1. Start the device

### Enable Developer Mode
1. On the Android device, open Settings → About emulated device
1. Find the Build number. Tap it seven times quickly.
1. It should say "You are now a developer!"

### Enable USB debugging
1. System → Developer options → USB debugging → on

### Download the Engage app
1. On the PC, download the app from: https://apkpure.com/eptura-engage/com.condecosoftware.condeco
1. If it's an apkx, extract it using 7-Zip to `C:\Temp\engage`

### Instruct the Android device to install the app
1. `cd "C:\Program Files (x86)\Android\android-sdk\platform-tools"`
or
`cd "C:\users\[username]\AppData\Local\Android\Sdk\platform tools"`
1. `.\adb.exe install-multiple "C:\Temp\engage\com.condecosoftware.condeco.apk" "C:\Temp\engage\config.arm64_v8a.apk" "C:\Temp\engage\config.en.apk" "C:\Temp\engage\config.mdpi.apk"`
1. Confirm the app is now installed on the Android device

### Install HTTP Toolkit to inspect traffic
1. On the PC, download and install HTTP Tool kit from: https://httptoolkit.com/
1. Run HTTP Toolkit and click `Android Device via ADB`
1. On the Android device, it should now say 'Connected'
1. On the PC, in HTTP Toolkit on the left side click 'View'
1. Confirm some web requests are displayed

### Collect the token
1. On the Android device, log into Engage
1. In HTTP Toolkit, find the POST request to `LoginAPI/auth/authenticateusersecure`
1. On the right, scroll down to the Response Body.
1. The token should be listed, in GUID form such as `F0029539-6EAA-44C0-B35A-D6C525C63BAA`

### Use the token in condeco-cli
1. Run condeco in mobile mode, using `condeco-cli.exe --api mobile`
1. You can now add your service and choose 'Log in using token'