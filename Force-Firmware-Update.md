# Changing LPU238 Europa to LPU237 Ganymede

## Obtaining the Firmware File

* As of **September 15, 2025**, download the ROM file containing the latest firmware from the [repository](https://github.com/elpusk/public.lpu237.firmware/blob/main/lpu23x/lpu23x_00036_sbom.zip).
* Extract the downloaded archive and verify that `lpu23x_00036.rom` exists in the `rom` folder.

## Forcing a Firmware Change Using Mapper (`lpu230.exe`)

* Connect the MSR or iButton reader whose firmware you want to change.
* In Mapper, click the **"Selects Device"** button to establish the communication channel.
* To manually select the firmware from a single ROM file, select the **"Full Info"** radio button in the **"Information"** group box at the bottom.
* Click the **"Update Firmware"** button, select the `lpu23x_00036.rom` file downloaded above, and then select **"Ganymede"** from the drop-down list at the bottom.

<img width="482" height="452" alt="image" src="https://github.com/user-attachments/assets/ae4cdcb1-ff5c-46e5-90de-cfd4ba21b653" />

* Start the firmware update.
* After the update is complete, verify that **"Device Name"** has changed to **"Ganymede"**.
