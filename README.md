<div align="center">
  <img src="./docs/hex-lab.svg" width="56" alt="">
  <h1>Hex Lab</h1>
  <p><strong>Configure your Mars Gaming MMW-HEX16 directly in your browser.</strong></p>
  <p>16 programmable buttons · 6 DPI stages · Local profiles</p>
  <p><strong><a href="https://xruuu.github.io/hex-lab/">Launch Hex Lab ↗</a></strong> · <a href="#getting-started">Getting started</a> · <a href="#compatibility">Compatibility</a> · <a href="#running-locally">Running locally</a></p>
</div>

![Hex Lab button editor showing the first side button mapped to Ctrl + 1](./docs/hex-lab.png)

## A profile for every game

Click a button on the mouse diagram to choose what it does. In a strategy game, you might bind the first side button to **Ctrl + 1** to create a control group. Switch to another profile and the same button can mute your audio.

| Feature | What you can do |
| --- | --- |
| **Buttons** | Map any button to a key, keyboard shortcut, or media control. |
| **Performance** | Set DPI stages, adjust the polling rate, and fine-tune Motion Sync, Angle Snapping, and Ripple Control. |
| **Lighting** | Customize RGB colors and effects. |
| **Macros** | Record a sequence, review each event, and adjust delays before applying it. |
| **Profiles** | Save configurations in your browser, import PSF profiles, and export backups. |

## Getting started

The interface is in Spanish. The steps below include the labels you’ll see on screen.

1. Open [Hex Lab](https://xruuu.github.io/hex-lab/) in **Chrome or Edge on desktop**.
2. Select **Continuar local** to explore the editor without a mouse, or **Importar perfiles** to import existing profiles.
3. Select **Conectar ratón** and grant access to your mouse when prompted. Check the sidebar for connection status and battery level.

> [!IMPORTANT]
> While your mouse is connected, supported settings apply automatically as you edit them. To send macros to the mouse, select **Aplicar macros**. Opening Hex Lab, reconnecting the mouse, or selecting a local profile leaves pending changes unsent.

Your profiles stay in your browser. Before switching computers, browsers, or site addresses, export a backup from **Perfiles** and import it in the new location.

## Compatibility

Hex Lab uses **WebHID** to communicate with your mouse. You can explore the editor without connecting a device.

- **Live DPI tracking.** The 2.4 GHz E9 receiver reports which of the six DPI stages is active. The numeric value comes from your local profile. For example, if Hex Lab shows stage 1 at 800 DPI, the receiver confirms only that stage 1 is active.
- **In-game bindings.** All 16 buttons are programmable. The E9 receiver exposes five native mouse buttons to games. For the remaining buttons, choose keys or shortcuts your game supports.
- **Profile selection.** The selector shows the local profile you’re editing. Hex Lab cannot read which profile is active in the mouse’s onboard memory.

## Running locally

<details>
<summary><strong>Run Hex Lab on your computer</strong></summary>

Select **Code → Download ZIP** and extract the archive. With Python 3 installed, open a terminal in the folder containing [index.html](./index.html) and run the command for your operating system.

| Operating system | Command |
| --- | --- |
| Windows | `py -m http.server 8000 --bind 127.0.0.1` |
| macOS and Linux | `python3 -m http.server 8000 --bind 127.0.0.1` |

Open [localhost:8000](http://localhost:8000/) in Chrome or Edge. Press **Ctrl + C** in the terminal to stop the server.

</details>

---

<sub>Hex Lab is an independent project for the MMW-HEX16 and is not affiliated with Mars Gaming.</sub>
