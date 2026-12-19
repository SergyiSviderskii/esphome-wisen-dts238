# ESPHome Integration for DTS-238-7 Three-Phase Smart Meter (WISEN / Hekr Protocol)

Local ESPHome firmware integration for the **DTS-238-7** three-phase smart meter (**WISEN / Hekr Protocol**). Provides complete cloud-free Home Assistant integration via Local API with physical button fail-safe support.

---

A custom firmware setup to integrate the **DTS-238-7** three-phase electric energy meter into **Home Assistant** completely locally via **ESPHome**, bypassing the cloud. This hardware natively uses the WISEN application and communicates over the **Hekr Protocol**.

### 💡 Project Overview
* **Hardware:** DTS-238-7 Three-Phase DIN-Rail Energy Meter
* **Protocol:** I couldn't find an exact protocol, so I relied on a single Chinese-language website [Hekr Protocol](https://docs.hekr.me/protocol/) though it was rather inaccurate and didn't quite match this specific device. I used a utility called Termite to read the data exchange between the microcontroller and the peripheral unit.
* **Integration Engine:** ESPHome (Local API)
* **Control Layer:** Complete feature parity with factory firmware, exposing per-phase and total active/reactive energy metrics, voltage, current, power factor, protection limits, prepayment settings, and remote relay switching.

### ⚠️ Fail-Safe Architecture Note
If the smart meter is turned **OFF** via software (Home Assistant) and the main house power is lost, your Wi-Fi router will drop offline (if the meter acts as the main grid entry point). **You can always turn the meter back ON physically by pressing the top hardware button on the device itself (with a 5-second hold, check the photos folder).** The physical button remains completely operational as a fail-safe override.

---

### 🛠️ Step-by-Step Installation Guide

#### 1. Hardware Modification
1. Disassemble the DTS-238-7 meter case.
2. Carefully unsolder the internal ESP Wi-Fi module from the main board.
3. Connect the unsoldered ESP module to your USB-UART programmer (`GND`, `3.3V`, `TX`, `RX`).

#### 2. Firmware Configuration & Flashing
1. Open your **ESPHome Dashboard** in Home Assistant.
2. Ensure your `secrets.yaml` file is configured using the `secrets.yaml` template provided in this repository (Wi-Fi credentials, fallback hotspot password, API key, etc.).
3. Copy the `smart-metr-electricity.yaml` configuration from this repository into your ESPHome configuration folder (all required `packages` and the custom `smdst2387` component will be fetched automatically from this GitHub repository during compilation).
4. Adjust the `substitutions` block at the top of `smart-metr-electricity.yaml` if needed (such as `friendly_name`, `installation_area`, or `password_ota`), then compile and flash the firmware via USB-UART.

#### 3. Reassembly & Deployment
1. Solder the flashed ESP module back onto the meter's PCB.
2. Reassemble the plastic housing.
3. Mount the meter on the DIN-rail and turn on the main power. The device will automatically connect to your Wi-Fi network and appear in Home Assistant.

#### 4. Dashboard Visualization
* Use the provided `lovelace.yaml` file to build a comprehensive visualization and control card for your Home Assistant dashboard (supports lock protection, protection limits, prepayment settings, and per-phase metrics).

### Alternative: Remote Installation via GitHub Packages (No Manual File Copying)

Instead of manually copying folders to `/config/esphome/`, you can pull the configuration and custom component directly from this GitHub repository. 

Create a new device in ESPHome, make sure all required keys from `secrets.yaml` are added to your local `/config/esphome/secrets.yaml`, and paste the following configuration:

```yaml
# electric meter DTS-238-7 WISEN integration homeassistant


# Simply omitting a value in the firmware’s "password_ota" (configuration/metadata) does not
# eliminate the empty value—even empty quotation marks still act as a "passport" entry.
# To get rid of it completely, you need to comment it out in the code itself.  
substitutions:
  hostname: smart-metr-electricity              # device name    
  friendly_name: "🏠 Main Power Monitor"        # custom device name
  password_ota: ""                              # set the device profile via an over-the-air (OTA) firmware update
  installation_area: "house"                    # location zone


packages:
  smart_metr_electricity:
    url: https://github.com/SergyiSviderskii/esphome-wisen-dts238.git
    ref: main
    files:
      - smart-metr-electricity.yaml
    refresh: 1d # Use 'never' to lock the version, or '1d' to check for updates daily
```
---

### Note on Configuration & Flashing

The configuration of the header files and the firmware flashing process are identical across all my repositories. You can find a detailed step-by-step guide in my [Thermostat HY02B05 Repository](https://github.com/SergyiSviderskii/THERMOSTAT-HY02B05-TYUA-PROTOCOL---VERSION-1-ESPHOME-HOMEASSISTANT).

Additionally, hardware connection and flashing details for all devices listed here can be found in the official [ESPHome Documentation](https://esphome.io). All device names provided correspond to the actual manufacturer model names.

> **OTA Password Note:** To ensure over-the-air (OTA) updates work properly, note that the OTA password setting (`password_ota`) is enabled (uncommented) by default in the configuration file. If you prefer not to use it, simply comment it out. I keep this feature active as a useful carryover from earlier ESPHome versions—it provides an extra layer of safety to prevent accidentally flashing the wrong firmware when managing multiple identical devices in the same home.
