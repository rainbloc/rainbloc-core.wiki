## 2 Change App Icon
How to change App Icon, 
It was easy to change App Icon.

We are using flutter_launcher_icons. Let's take a look in our ```pubspec.yml``` under **_dev_dependencies_** we have _**flutter_launcher_icons**_. This plugin will help to us to change the App Icon.

<img src="https://i.imgur.com/DvPhAqf.png" width="375"/>

## Step by step


#### ~Step 1, Create app launcher adaptive icon images(png).

I suggest you to implement adaptive icon for your app launcher icon. See below guidelines to make your app launcher icon.

* [Adaptive Icon](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive)
* [How to add App Launcher](https://medium.com/@psyanite/how-to-add-app-launcher-icons-in-flutter-bd92b0e0873a)

<img src="https://i.imgur.com/RfkU5lC.png" width="375"/>

Note: 
The rules are : 
1. Both layers must be sized at 108 x 108 dp.
2. The inner 72 x 72 dp of the icon appears within the masked viewport.
3. The system reserves the outer 18 dp on each of the 4 sides to create interesting visual effects, such as parallax or pulsing.

And then you need to save your png's files in ```assets/launcher/```.

<img src="https://i.imgur.com/Rse4Rvb.png" width="375"/>


#### ~Step 2,implement the launcher


Run the codes below
```
flutter packages pub run flutter_launcher_icons:main
```

it will replace IOS and Android Launcher Icon

#### ~Step 3,Run your application

``` flutter run ```

done