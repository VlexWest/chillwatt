<div align="center">

<img src="assets/icon/chillwatt.svg" width="88" alt="">

# Chillwatt

**A cooler, quieter Windows PC in one click.**<br>
Fast native app with real liquid glass, written in Rust 🦀

<img src="docs/demo.webp" width="860" alt="Chillwatt on a Ryzen 7 5800X: 83 °C on Full speed, 53 °C on Chill">

<sub>Real recording. Heating up and cooling down is sped up 4x.</sub>

</div>

## ❄️ What it does

Your CPU boosts far above its base clock. That last bit of speed costs a lot of heat. Chillwatt turns boost off when you don't need it, through its own Windows power plan. Your plan is never edited and comes back when you quit.

Full load on a Ryzen 7 5800X, measured with the built-in proof test:

| | Your plan | Chill |
| --- | --- | --- |
| 🌡️ Temperature | 70 °C | **51 °C** |
| ⚡ CPU power | 93 W | **51 W** |
| 🏁 Speed | 100 % | 82 % |

One run on one PC, yours will differ.

## ✨ Features

- 🎚️ **Four levels:** Full speed, Balanced, Chill or your own GHz limit
- 🎮 **Autopilot:** picks a level when a game or app starts
- 🛡️ **Heat guard:** turns boost off by itself above your limit
- 📊 **Proof test:** shows what you gain and what it costs, as an image to share
- 🧊 **Live stats:** CPU and GPU temperature, power and CPU clock
- ⌨️ **Tray and shortcut:** `Ctrl+Alt+C` switches between Full speed and Chill
- 🔄 **Automatic updates:** signed, quiet and installed with one click
- 🌍 **English, German and Russian**, dark and light

## 📦 Install

1. Get the installer from [Releases](https://github.com/VlexWest/chillwatt/releases) (Windows 11, x64).
2. Windows may warn you, because the app isn't signed. Compare the file with its `.sha256`, then choose **More info** and **Run anyway**.
3. For CPU temperature and Heat guard, also install the free [PawnIO driver](https://pawnio.eu/). Everything else works without it.

Tested on one desktop PC with an AMD CPU and GPU. Intel, NVIDIA and laptops are supported in the code but untested. [Tell me how it goes](https://github.com/VlexWest/chillwatt/issues).

## 🔒 Privacy

No telemetry, no account, no ads. Once a day Chillwatt looks on GitHub for a new version, which you can switch off. GitHub sees that like any other download, Chillwatt adds nothing about you or your PC. Chillwatt also keeps daily totals of CPU power, temperature and cooling time. They stay on your PC and are never sent. The app runs without admin rights. Only two small helpers need them: one reads the CPU temperature, one installs updates you clicked on.

## 📄 License

Free for personal use. Commercial use needs a licence, [ask me](https://thewest.cc/?utm_source=chillwatt&utm_medium=readme). The full terms are in [LICENSE](LICENSE).

Built with [GPUI](https://gpui.rs), [GPUI Kit](https://gpui-kit.com), the glass engine from [rustyfiles](https://github.com/gelenmedya/rustyfiles) and [PawnIO](https://pawnio.eu/). Details in [THIRD_PARTY.md](THIRD_PARTY.md).

<div align="center">

<img src="assets/icon/crystal.svg" width="16" alt=""> by [Alex West](https://thewest.cc/?utm_source=chillwatt&utm_medium=readme)

</div>
