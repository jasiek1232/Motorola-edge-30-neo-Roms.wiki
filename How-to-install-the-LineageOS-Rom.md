1. Unlock the bootloader (if you haven't already) here is a guide from Motorola( https://en-us.support.motorola.com/app/standalone/bootloader/unlock-your-device-a)
2. Download TWRP from one of the releases (https://github.com/jasiek1232/Motorola-edge-30-neo-Roms/releases), 
Download the SDK platform tools (https://developer.android.com/tools/releases/platform-tools) 
And the rom itself (https://github.com/jasiek1232/Motorola-edge-30-neo-Roms/releases)
3. Extract the SDK platform tools, copy the rom and TWRP to the platform tools folder and open CMD in the platform tools folder
4. Reboot your phone while holding the volume down button and connect your phone to your PC
5. In CMD type in "fastboot boot (put the TWRP image here)"
6. After TWRP boots click "Advanced > ADB Sideload"
7. In CMD type in "adb sideload (put the LineageOS package here)", it might say "Signature Verification Failed Install Anyway?" click Yes
8. After it installs reboot it and it might ask you to factory reset your phone but after you factory reset your phone you should be good to go :)

(Optional) If you want gapps (Google apps) then
1. Download mind the gapps (https://mindthegapps.com) and copy the package to the platform tools folder
2. Reboot your phone while holding the volume down button and click the volume down/up button until you see "Recovery Mode"
3. You should be booted to LineageOS recovery but you can still use TWRP
- if your using TWRP then click "Advanced > ADB Sideload"
- if your using LineageOS recovery then click "Apply Update > Apply Update From ADB" and connect your phone to your PC
4. On your PC with CMD open in the platform tools folder type in "adb sideload (put the mind the gapps package here)"
5. After the installation, reboot your phone and your good to go :)