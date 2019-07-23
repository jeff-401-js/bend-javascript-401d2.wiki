Much of React Native is cross platform, which means that much of the code is reusable for either android or ios.  However, you may want to implement separate visual components for iOS and Android.  This means that you would either need to use platform specific file extensions or Native provides you a handy platform module to use.

**Platform module**

React Native provides a module that detects the platform in which the app is running. You can use the detection logic to implement platform-specific code. 

```
import {Platform, StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  height: Platform.OS === 'ios' ? 200 : 100,
});
```

**Detecting the Android version**

On Android, the Platform module can also be used to detect the version of the Android Platform in which the app is running

```
import {Platform} from 'react-native';

if (Platform.Version === 25) {
  console.log('Running on Nougat!');
}
```

**Detecting the iOS version**

On iOS, the Version is a result of -[UIDevice systemVersion], which is a string with the current version of the operating system. An example of the system version is "10.3". For example, to detect the major version number on iOS:

```
import {Platform} from 'react-native';

const majorVersionIOS = parseInt(Platform.Version, 10);
if (majorVersionIOS <= 9) {
  console.log('Work around a change in behavior');
}
```

**If your code is more complex**

* consider splitting the code out into separate files. React Native will detect when a file has a .ios. or .android. extension and load the relevant platform file when required from other components.

* React Native will automatically pick up the right file based on the running platform.