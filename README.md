# Smart Farm

**English** | [Bahasa Indonesia](README.id.md)

Smart Farm is an Android app, built with Flutter, that helps farmers read the conditions in their field. It shows live temperature, soil moisture and light readings from a sensor box, draws their history, and says in plain words when something needs attention.

I built it for my final-year research at Universitas Islam Indonesia. Ten farmers tried the app, and it scored 86 out of 100 on the System Usability Scale. The study was published in the [International Journal of Informatics and Computation](https://ijicom.respati.ac.id/index.php/ijicom/article/view/173) in March 2026.

<p align="center">
  <img src="docs/images/field.webp" width="720" alt="The app on a phone next to the white sensor box in a rice field, showing an air temperature of 35.2 °C">
</p>

## What it does

- **Live readings.** Air temperature and humidity, soil moisture and light. The numbers change when the reading in the database changes.
- **History.** The app saves a reading once a minute while it is open, and draws temperature, soil moisture and light as line graphs.
- **Tips.** A card turns the numbers into words, for example that the soil is dry and needs watering.
- **Alerts.** A reading outside the safe range is added to a list in the app, with a counter on the home screen.
- **Five-day forecast.** Temperature and soil moisture for each day.
- **Sensor switches.** A sensor can be turned off in the app. The home screen then shows it as off instead of its values.

The interface is in Indonesian.

<p align="center">
  <img src="docs/images/home.webp" width="280" align="top" hspace="8" vspace="8" alt="Home screen with a tips card that lists temperature, soil moisture and light, and says all conditions are normal and stable">
  <img src="docs/images/forecast.webp" width="280" align="top" hspace="8" vspace="8" alt="Five-day forecast with a temperature and a soil moisture value for each day">
</p>

<p align="center">The home screen with the tips card, and the five-day forecast. Both are from December 2025.</p>

## How it works

1. The sensor box writes its latest reading to Firebase Realtime Database.
2. The app listens to that reading and updates the numbers, the graphs and the tips card.
3. Every new reading is compared with the limits below. If it is outside them, the app saves an alert.

| Reading | Too low | Too high |
| --- | --- | --- |
| Air temperature | below 20 °C | above 35 °C |
| Soil moisture | below 30% | above 80% |
| Light | below 5,000 lux | above 50,000 lux |

The tips card follows fixed rules too, not a trained model. It has a tip for dry soil, for heat, and for light that is too weak or too strong. Cold air and very wet soil raise an alert but have no tip yet.

The latest reading is stored at `SmartFarm/Data_Terbaru` and shared by all accounts. The rest is kept per account, under `SmartFarm/User/<id>`:

| Node | What it holds |
| --- | --- |
| `History` | Saved readings for the graphs |
| `Notifikasi` | Alerts |
| `Sensor_Control` | Which sensors are switched on |
| `Forecast` | The five-day forecast. The app only reads it |

Built with Flutter and Dart, Firebase Realtime Database, [fl_chart](https://pub.dev/packages/fl_chart) for the graphs and [video_player](https://pub.dev/packages/video_player) for the clip on the home screen.

## Run it yourself

You need Flutter 3.35 or newer, the Android SDK with a phone or an emulator, and a Firebase project of your own.

1. Get the code and its packages.

   ```sh
   git clone https://github.com/nrandran/smartfarm1.git
   cd smartfarm1
   flutter pub get
   ```

2. In the [Firebase console](https://console.firebase.google.com/), create a project and then a Realtime Database. Test mode is enough for a trial, but it lets anyone read and change the data, so use made-up data only.

3. Add an Android app with the package name `com.example.app_smart_farm`. Download its `google-services.json` and use it to replace the one in `android/app/`, which belongs to the original project.

4. Without a sensor box, give the app something to show. Save this sample as a `.json` file and import it on the Data tab of the database.

   ```json
   {
     "SmartFarm": {
       "Data_Terbaru": {
         "suhu": 36.5,
         "suhu_status": "Panas",
         "kelembapan_udara": 62,
         "persentase_kelembapan_tanah": 25,
         "kelembapan_tanah_status": "Kering",
         "intensitas_cahaya": 12000,
         "intensitas_cahaya_status": "Normal",
         "waktu": "2026-01-08 12:00:00"
       }
     }
   }
   ```

   The soil in this sample is dry and the air is hot, so the app shows a tip and adds an alert.

5. Start the app, then create an account on the first screen.

   ```sh
   flutter run
   ```

The forecast card says that no forecast is available until there is one in the database.

## Project structure

```text
lib/
  main.dart                            start-up and welcome screen
  daftar_page.dart                     registration
  LoginPage.dart                       login
  HomePage.dart                        readings, graphs, history, forecast
  AITipsCard.dart                      rule-based tips
  NotificationPage.dart                list of alerts
  DeviceControlPage.dart               sensor switches
  ProfilPage.dart                      profile and log out
  data_logger_service.dart             not used by the app
  services/notification_service.dart   limits and alerts
assets/                                pictures, icons and the home screen clip
android/                               Android project
test/                                  one widget test, for the welcome screen
```

## The study

I started with interviews to learn what farmers need to know in the field. Temperature, humidity and alerts for extreme conditions came first. The app then grew through the prototyping method: build a version, let farmers try it, improve it.

- **Black box testing.** All five main features passed: registration, login, monitoring, data storage with graphs, and notifications.
- **Usability.** Ten farmers aged 23 to 70, from several villages, tried the main features and answered the System Usability Scale. The score was 86. The usual average is 68.

> Adhi, N. S., and Irianto, K. D. (2026). Evaluation of Smart Agriculture Prototype using SUS Method. *International Journal of Informatics and Computation*, 8(1), 209–218. [Read the article](https://ijicom.respati.ac.id/index.php/ijicom/article/view/173)

## Limitations

- Ten people is a small group, and the test measured how easy the app is to use, not its effect on a harvest.
- All accounts read the same sensor box.
- Alerts appear only inside the app, while it is running. There are no push notifications.
- The program on the sensor box and the calculation behind the forecast are not in this repository.
- Only Android is set up. iOS, web and desktop have no Firebase configuration.
- This is a research prototype. It has not been hardened for public release.

## Author

Nurandra Satya Adhi. I did the research, design, app and testing myself, supervised by Kurniawan D. Irianto. More of my work is in [my portfolio](https://portofolio-nurandra-satya-adhi.vercel.app).
