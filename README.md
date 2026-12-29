# Tatar Language Pack for AnySoftKeyboard

> AnySoftKeyboard өчен татар теле пакеты.

An add-on that brings Tatar to [AnySoftKeyboard](https://github.com/AnySoftKeyboard/AnySoftKeyboard) on Android. It is not a standalone keyboard: install AnySoftKeyboard first.

> Бу аерым клавиатура түгел. Башта AnySoftKeyboard кушымтасын урнаштырыгыз.

Tatar-specific letters: **Ә ә, Ө ө, Ү ү, Җ җ, Ң ң, Һ һ**

## Screenshots

> Скриншотлар.

<!-- Put images in docs/screenshots/ with these names -->
<!-- Рәсемнәрне docs/screenshots/ папкасына шушы исемнәр белән куегыз -->

| Tatar layout | Settings | Typing |
|---|---|---|
| ![Tatar layout](docs/screenshots/layout.png) | ![Settings](docs/screenshots/settings.png) | ![Typing](docs/screenshots/typing.png) |

## Requirements

> Кирәкле әйберләр.

- An Android phone or tablet with AnySoftKeyboard (Google Play or F-Droid)
- For building from source: Git, Android Studio (or a JDK and the Android SDK)

## Option A: Install a ready APK

> Әзер APK файлын урнаштыру.

1. Download the APK from this repository's **Releases** page, if a release is available. Otherwise use Option B.
2. Open the file on your device.
3. If Android asks, allow your browser or file manager to install unknown apps.
4. Tap **Install**. You can turn that permission off afterwards.

## Option B: Build from source

> Башлангыч кодтан җыю.

```bash
# Clone the repository
# Репозиторийны күчереп алу
git clone https://github.com/m-1-m-2m2-m-1/AnySoftKeyboard-LanguagePack-Tatar.git
cd AnySoftKeyboard-LanguagePack-Tatar

# List branches: the Tatar sources may be on a separate branch
# Тармакларны карау: татар коды аерым тармакта булырга мөмкин
git branch -a

# Build a debug APK (Linux / macOS)
# Тикшерү өчен APK җыю
./gradlew assembleDebug

# Windows
gradlew.bat assembleDebug

# Find the built APK (Linux / macOS)
# Әзер APK файлын табу
find . -name "*.apk"
```

### Install over USB (ADB)

> USB аша урнаштыру.

1. Enable **Developer options** (tap **Build number** seven times).
2. Turn on **USB debugging** and connect the device.
3. Run:

```bash
# Check that the device is visible
# Җайланма күренәме, тикшерү
adb devices

# Install or update; replace the path with yours
# Урнаштыру яки яңарту; юлны үзегезнекенә алыштырыгыз
adb install -r path/to/your.apk
```

## Enable the keyboard

> Клавиатураны кабызу.

1. In Android settings, open the on-screen keyboard list and enable **AnySoftKeyboard**.
2. Select AnySoftKeyboard as the current input method.
3. Open **AnySoftKeyboard settings → Keyboards** and enable the Tatar layout.
4. Switch layouts with the language key on the keyboard.

Menu names vary between Android and AnySoftKeyboard versions.

> Меню исемнәре төрле версияләрдә аерылырга мөмкин.

## Troubleshooting

> Проблемаларны чишү.

| Problem | What to try |
|---|---|
| Tatar layout is not listed | Check that the pack is installed, then restart AnySoftKeyboard or the device |
| `App not installed` | Uninstall the older copy of this pack (it may have a different signature) |
| `./gradlew: Permission denied` | Run `chmod +x gradlew` |
| `SDK location not found` | Open the project in Android Studio, or set `sdk.dir` in `local.properties` |
| Gradle or Java version error | Use the JDK version that matches the Gradle version in `gradle/wrapper/gradle-wrapper.properties` |

## Contributing

> Проектка ярдәм итү.

Bug reports and pull requests are welcome, especially fixes to the layout, dictionary and Tatar text.

> Хаталар турында хәбәр итегез, төзәтмәләр җибәрегез.

## License

> Лицензия.

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).

> Проект GNU GPL 3.0 лицензиясе нигезендә таратыла.

Parts derived from the AnySoftKeyboard language pack template and third-party dictionaries remain subject to their original licenses and notices.

> AnySoftKeyboard шаблоныннан һәм читтән алынган сүзлекләрдән булган өлешләр үз лицензияләрен һәм искәрмәләрен саклый.
