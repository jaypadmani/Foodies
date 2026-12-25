<div align="center">

<img src="app/src/main/ic_launcher-playstore.png" alt="Foodies logo" width="160">

# Foodies

**An Android food ordering app interface, built with Java and Material Design.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Java-ED8B00)
![Min SDK](https://img.shields.io/badge/Min%20SDK-16-blue)
![Target SDK](https://img.shields.io/badge/Target%20SDK-31-blue)

[Download the APK](app/release/app-release.apk)

</div>

## About

Foodies shows the main journey of a food ordering app: browse dishes by category, look at daily meals and offers, open a dish, and go through to an order confirmation screen.

It is a front-end project. The focus is on Android layouts, navigation and lists, and all dishes are sample data stored in the app.

## Features

- **Home:** choose pizza, burgers, fries, ice cream or sandwiches, and the dish list below updates to match
- **Dish details:** tap a dish to see its photo, rating and price in a bottom sheet
- **Daily meals:** breakfast, lunch, dinner, dessert and coffee, each with an offer and its own menu
- **Favourites:** swipe between Featured, Popular and New tabs
- **Cart and order:** a cart screen that leads to an order confirmation
- **Welcome, sign-in and registration screens**
- **Navigation drawer** to move between the main sections

## Tech stack

| Area | Used |
|---|---|
| Language | Java 8 |
| UI | XML layouts, Material Components, ConstraintLayout, RoundedImageView |
| Lists and tabs | RecyclerView, ViewPager2, TabLayout |
| Navigation | AndroidX Navigation, Navigation Drawer |
| View access | View Binding, `findViewById` |
| Build | Gradle 7.0.2, Android Gradle Plugin 7.0.0 |

## Getting started

**You need:** Android Studio, JDK 11, Android SDK 31, and an emulator or phone running Android 4.1 or later.

1. Clone the repository:

   ```bash
   git clone https://github.com/jaypadmani/Foodies.git
   ```

2. Open the `Foodies` folder in Android Studio.
3. If the SDK is not found, set `sdk.dir` in `local.properties` to your own Android SDK path.
4. Let Gradle sync, then press **Run**.

## Project structure

```text
app/src/main/
├── java/com/example/foodies/
│   ├── activites/      Welcome, sign-in, registration, meal details, order confirmation
│   ├── adapters/       RecyclerView adapters
│   ├── fragments/      Featured, Popular and New tabs
│   ├── models/         Data classes for dishes, meals and cart items
│   ├── ui/             Home, Daily Meal, Favourite and Cart screens
│   └── MainActivity.java
└── res/                Layouts, images, menus and navigation graph
```

## Contributing

Ideas, bug reports and pull requests are welcome.

## License

Available under the [MIT License](https://choosealicense.com/licenses/mit/).

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
