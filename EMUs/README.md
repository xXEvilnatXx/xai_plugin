# PS1/PS2 EMUs Installer

You can check and download the latest PS1/PS2 emulators update package

Packages should work for every CFW version from 4.85 to 4.93 version

- **ps2_emu_updater_cobra.pkg:** Install OFW PS1 and PS2 emulators compiled with Cobra
- **ps2_emu_updater_mod.pkg:** Install PS1 and PS2 emulators modified by mrjaredbeta and kozarovv

The application uses beeps to let the user know if the update has been completed successfully or not, this is the list of beeps:

- **SINGLE BEEP:** Update completed successfully
- **DOUBLE BEEP:** Firmware not supported
- **TRIPLE BEEP:** Error when updating


## Updater package version: 1.22 :package: :new:
**<ins>ps2_emu_updater_mod.pkg</ins>**
- ps2_netemu.self / ps2_gxemu.self
   - Added option to set custom/dynamic temp/speed in PS2 games (need latest EMUs from kozarovv)
   - fan.bin layout for custom values
   		/dev_hdd0/vm/ne/fan.bin
   		/dev_hdd0/vm/gx/fan.bin
   		byte[0] = is_auto_mode
	 	byte[1] = max_temp_for_auto
	 	byte[2] = manual_speed
		If byte[0] is 0, manual_speed is used
		If byte[0] is not 0, max_temp_for_auto is used (value 01 is recommended for future compatibility)

## Updater package version: 1.21 :package:
- ps2_netemu.self / ps2_gxemu.self 
   - FAN settings loading on PS2 game boot
   - Max temp in range 60-75°C (0x3C - 0x4B)
   - Place the FAN control file in dev_hdd0/vm/gx/fan.bin for gxemu
   - Place the FAN control file in dev_hdd0/vm/ne/fan.bin for netemu
   - Since fan control is critical feature, USE WITH CAUTION

## Updater package version: 1.20 :package:
**<ins>ps2_emu_updater_mod.pkg</ins>**
- ps2_gxemu.self
	+ CELL/RSX/SB(South Bridge)/FPS indicator
	+ Control of FAN speed from the emulator
	+ Fix for 'Crazy Taxi Greatest Hits' 

## Updater package version: 1.10 :package:
**<ins>ps2_emu_updater_mod.pkg</ins>**
- Updated ps2_netemu.self, implemented manual/auto/SYSCON temps (By kozarovv and mrjaredbeta)
- Fixed FPS display to not show random values for the first 1-2 seconds after enabling the menu
- Added Fan Control (Manual and Automatic)
- Added current Fan Settings display (Select button in the main menu, also when changing the current fan mode)

## Updater package version: 1.0 :package:
- Initial release


## ps2_netemu.self (MOD)
**<ins>WARNING!</ins>** New fan related functions require a single patch in LV1.
The emulator is not compatible with firmware that lacks that patch.
(https://www.psdevwiki.com/ps3/Talk:PS2_Emulation#Patch_System_Manager_to_allow_PS2_emulators_Fan_Control)

To set manual mode fan speed, in the main menu press **SQUARE** and:
- **LEFT D-PAD:** -1%
- **RIGHT D-PAD:** +1%
- **L1:** -5%
- **R1:** +5%

In manual mode, fan speed is limited to a 21% - 80% range. Trying to go higher does nothing, trying to go lower re-enables Syscon Mode automatic fan control.
**<ins>WARNING!</ins>** Keeping your fan speed in the range of 21% - 30% for a longer time can be harmful to the PS3!
Remember that when the FAN is set to manual speed, it will not ramp up if the PS3 is overheating!
Use the 21% - 30% range only if you are 100% sure that your PS3 is not having overheating issues.

To set a new automatic fan speed mode, in the main menu press **SQUARE + START**

This mode has 4 different settings available (toggle them through the next **START + SQUARE** presses).
Modes are 60°C/65°C/70°C/75°C. This is the maximum temperature that the new auto mode will try to maintain by changing the current fan speed.
At first, the fan speed can be a little high, but give it 2-3 minutes and it will find the lowest fan speed that ensures the selected temperature is maintained.
When the mode is 75°C, the next press of **START + SQUARE** will revert to syscon mode.

## ps2_gxemu.self (MOD)
**<ins>WARNING!</ins>** New fan related functions require a single patch in LV1.
The emulator is not compatible with firmware that lacks that patch.
To enable menu indicator press **PS BUTTON** to invoke gxemu menu and hold **SQUARE** button. Controller string will temporarily be replaced by indicators (while holding SQUARE).
(https://www.psx-place.com/threads/release-ps2_gxemu-modded-by-kozarovv-fan-control-in-game-cell-rsx-fps-indicators.47809/)

Full button combo map in emu's menu:
- **SQUARE:** Shows temps/FPS indicators
- **SQUARE + SELECT:** Shows current fan mode
- **SQUARE + START:** Toggle fan mode (MANUAL(SYSCON) / AUTO 60 / AUTO 65 / AUTO 70 / AUTO 75)
- **SQUARE + DPAD R/L:** Fan speed +/-1% (while being in MANUAL mode)
- **SQUARE + R1/L1:** Fan speed +/-5% (while being in MANUAL mode)
- **CIRCLE + SELECT:** Enable in-game indicators. Press and hold for 3 seconds button combo (Works only in-game)
- **SQUARE + SELECT:** One-time popup with temps/FPS indicators

## Custom dynamic/static FAN Control values for PS2 EMUs (By kozarovv and mrjaredbeta)
The latest emulators introduce a single new feature: fan settings loading on PS2 game boot. Now, you can simply place the correct file into the folder, and the chosen fan mode will be enabled automatically. The file still needs to be edited manually, and there are no plans to add file saving to the emulator GUI, as it’s a lot of work for something most users will set once and forget.  

fan.bin layout:  
- **byte[0] =** is_auto_mode  
- **byte[1] =** max_temp_for_auto  
- **byte[2] =** manual_speed  

If byte[0] is 0, manual_speed is used
if byte[0] is not 0, max_temp_for_auto is used (value 01 is recommended for future compatibility).
The file must be exactly 3 bytes, with unused values filled with 00 or FF. The release includes a file set to auto mode with a 65°C max temp.  

Safety measures ensure incorrect values are clamped to safe ranges (60–75°C for auto, 21–80% for manual speed). Values are hexadecimal, e.g. 01 41 00 means auto mode with a 65°C limit (0x41 = 65).
The file allows setting max temp in range 60-75°C (3C-4B), thus make possible values which are normally unavailable in GUI like 63, 67, 72, etc.
Place the fan control file in **dev_hdd0/vm/ne/fan.bin** for netemu (create the 'ne' folder if needed) or **dev_hdd0/vm/gx/fan.bin** for gxemu (create the 'gx' folder if missing). These files can be overwritten by LV2 apps like Webman MOD, option to set auto fan speed can be added to Webman MOD when emulators prove to be stable.  

Since fan control is critical feature, **USE WITH CAUTION**.
Fan features require firmware with a patched service manager, such as Evilnat 4.92.2/4.93.

What's next? I need to rewrite all my patches for netemu. While they work fine and should be safe to use, code quality is terrible. New features were added on top of ready to release code. Some changes were squeezed into the middle to add bugfixes, etc..
I need to backport notification hack from gxemu to netemu to enable ingame fps and temps display. Gxemu need some cleanup too, but it is much better in term of code quality.
Finally. I started work to enable fan control on ps2emu. It will take some time as every emulator have very different vuart implementations and additionally ps2emu is little bit short on code space.

Thanks to kamilb880 for testing and some cool ideas!


## Credits
- Thanks to kozarovv and mrjaredbeta for his great research about PS2 EMUs
- Big thanks to kamilb880 for testing this so many times
- Evilnat and Aldotools for original cobra fan control algorithm, on which auto mode implementation heavily relies on
