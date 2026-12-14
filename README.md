# MST2_EU_AU_P0962D_CP_AA_BG

Firmware update for the **Audi MIB2 STD2Plus** head unit (`MST2_EU_AU_P0962D`, HMI `HMI_AU_MIB2_S_EU_G21_C8P_174700`) that adds **Apple CarPlay**, **Android Auto** and a **Bulgarian** menu language to the original Audi software.

## New functionality

| Feature | What you get |
|---|---|
| **Apple CarPlay** | Wired CarPlay over the car's USB port, in the Audi menus (smartphone interface). |
| **Android Auto** | Wired Android Auto over USB. The MMI knob and buttons work in Android Auto. |
| **Bulgarian language** | *Settings > Language > Български*, with a Bulgarian flag. It is a new 41st language: Russian and all other languages are unchanged. |
| **Voice in Bulgarian mode** | Screens are Bulgarian. Navigation voice, voice control and spoken reminders (e.g. "mobile phone still in the vehicle") stay **English**, because the unit has no Bulgarian voice. |
| **Version information** | *Settings > Version information* shows "CarPlay and Android Auto by Congo" under the software version, in every language. |

## Confimrmed working MMI part numbers
List will be updated when there is user feedback :)
| HW Part no | HW Rev |
|---|---|
| 8W0035824A | 710 |
| 8W0035824C | 721 |
| 81A035824D | 722 |
* 8W0035824A is where it all started.

## WiFi
The module is equipped with a Bluetooth/Wi-Fi unit with part number **UGZZF-2 02A**, which does not include Wi-Fi functionality.
Replacing it with a **UGZZF-1 02A**, or another compatible UGZZF-1 unit from VW Delphi or Technisat, will enable Wi-Fi functionality.
At this stage, I do not plan to implement the Wi-Fi smartphone integration option due to time constraints.
![BTMOD](pictures/BTMOD.jpg)

## What was done

**CarPlay and Android Auto**
- The CarPlay and Android Auto programs come from the VW firmware `MST2_EU_VW_P0891D` (the same hardware platform, built the same day as the Audi software).
- They were patched to the Audi system's internal event numbering and to the Audi USB media handler, and added to the system process list.
- The USB port was switched to device mode, which CarPlay and Android Auto need.
- The Audi smartphone-interface screens were added to the HMI (`TerminalMode.jar`).

**Bulgarian language**
- **Translation:** all 13,400+ menu texts were translated. 12,710 were reused from an existing MHI2 Bulgarian translation where the English and Russian texts match exactly; the remaining 708 were newly translated and checked.

**Tested on the car**
- CarPlay, Android Auto, Bulgarian menus and flag, English voice and reminders, and the Version information line all work.
- The system ran stable with automatic crash recovery switched back on (`platformrestart_no` removed).

## USB compatibility check
Audi smartphone interface requires that the car have full USB interface already installed.
If you have the Charge only one then Smartphone interface will not work. You need to change the AMI interface and install the required wiring.
![USB](pictures/USB.png)

## How to install

1. Download the software pack from [here](https://mega.nz/folder/1pg0mLbR#62Iy2sjDPBvMu1MiRGjokg)
2. Copy the **contents** of this folder to the root of an empty **FAT32 SD card**. `metainfo2.txt` must sit in the root of the card.
3. Start the engine, or connect a battery charger, so the voltage stays stable during the update. **Do not switch off the unit while it updates.**
4. Insert the SD card into the MMI.
5. Open the **green engineering menu** and activate **user defined mode** for the software update (SWDL).
6. Start the update: **Update > Manual SWDL**, choose the SD card, then **Select AP_ZR_BASE4 and MMC01 at least if unit is already on 0962**.
7. Confirm and wait until the update reports it is finished. The unit restarts by itself, maybe more than once.
8. Remove the SD card.

## After installing: check

- *Settings > Version information* shows "CarPlay and Android Auto by Congo".
- *Settings > Language > Български* switches the menus to Bulgarian.
- Connecting an iPhone (CarPlay) or an Android phone (Android Auto) by USB starts the smartphone interface.

## Coding

- 5F > Adaptation > Vehicle configuration > Apple_DIO and Google_GAL > Yes/Enabled/Installed
- 5F > Codinf > USB > iPOD.

## FEC Activation
Use this activator > https://mega.nz/file/0hBg0JxQ#YVcB5w8oF7GAkH4MK5mKaP9kmx64FvufC_c8DRbkn1U

## Good to know

- **Back to stock.** Flash the original `MST2_EU_AU_P0962D` package the same way (Manual SWDL > Select all).
- **Other languages are unaffected.** They keep their own texts, voice and keyboard.

## Support

<a href="https://buymeacoffee.com/congobgk">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217">
</a>

![Smartphone icon](pictures/ScreenShot_20140901_000141_MAIN_WIZAR_prOff.png)

![Carplay icon](pictures/ScreenShot_20140901_000116_MAIN_WIZAR_prOff.png)

![Android icon](pictures/ScreenShot_20140901_000217_MAIN_WIZAR_prOff.png)

![Version info](pictures/ScreenShot_20140901_000109_SETTINGS_VERSION_MAI_prOff.png)

![Lang info](pictures/ScreenShot_20140901_000049_SETTINGS_MMI_MAI_prOff.png)
