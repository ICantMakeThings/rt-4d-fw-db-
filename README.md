# RT-4D Firmware Archive

This repository is intended as a **Archive** for the RT-4D firmware that was previously available on GitHub but has since been removed, and for flashing instructions + other links.  

Want a RT-4D? Get one on [Aliexpress](https://s.click.aliexpress.com/e/_oDHzRqg) (referral link)

I also have a [Post on my website](https://icmt.cc/p/comparing-the-dm-1701-with-opengd77-with-the-rt-4d-/-dm-uv4r-with-modded-firmware/) comparing it to a similarly priced DMR radio (DM1701), But that one has [OpenGD77](https://www.opengd77.com/archive/index.html)

## Firmware & CPS

- **Flashing Video Guide:** [YouTube](https://www.youtube.com/watch?v=W1mcqlKWJXw)  
- **Flasher Tool:** [rt890-flash-rs releases](https://github.com/bricky149/rt890-flash-rs/releases)  
- **DMR Firmware:** [Download Link](https://cdn.shopify.com/s/files/1/0564/8855/8800/files/RT-4D_20250916_b65502d3-a976-4ad1-a66a-257663f37dba.zip?v=1758015875)  
- **CPS (Radio Programming Software):** [Download Link](https://cdn.shopify.com/s/files/1/0564/8855/8800/files/RT-4D_CPS_V1_24_250530.zip?v=1748596537)
- **Raftel Site:** [Here](https://www.radtels.com/pages/software-download)
*I will have the exe's [here](https://github.com/ICantMakeThings/rt-4d-fw-db-/releases/tag/aaaaa) aswell, in case...*

## Disclaimer

This repo is **not affiliated** with DualTachyon.

Just Archiving it since I think its great FW that no longer is hosted.

Remember this is beta fw, its unlikely but possible to brick your radio.

I've used beta39 and works great. but I'm also hosting beta40 and wip. cannot guarantee stability with them.

Please dont make issues on this repo expecting fixes, but I might make a known bugs tab.

**Works with iradio, KSU7, Radtel Versions.**

## Flashing

**winwoows only :< (Windows OS)**

#### Backup fw (Optional):
1. Connect your radio via a [**Kenwood-K Programing Cable**](https://s.click.aliexpress.com/e/_c4aTcrTz).  
2. Open **PowerShell window as Administrator**.  
3. Navigate to the folder containing `rt890-flash.exe`.  
4. Run the following command (replace COM**x** with the right com port):
   ```powershell
   .\rt890-flash.exe -4d -p COMx -o backup-name
   ```
5. Wait like 5 mins

#### Flash DMR FW:

0. Connect your radio via a [**Kenwood-K Programing Cable**](https://s.click.aliexpress.com/e/_c4aTcrTz). **Keep your radio off**
1. Open the [**DMR Software Upgrade Tool**](https://cdn.shopify.com/s/files/1/0564/8855/8800/files/RT-4D_20250916_b65502d3-a976-4ad1-a66a-257663f37dba.zip?v=1758015875) (Unzip).  
2. Click **Browse** and select the `.bin` firmware file. same folder as the tool.  
3. Select the right **COM port**.  
4. Click **Burn**
5. Now Hold the **Menu** button (the four-square button). Whilst holding, turn on the radio. Keep holding until text appears on the screen (Update in progress...)
6. Wait about 144 seconds.

#### Flash FW:

0. Connect your radio via a [**Kenwood-K Programing Cable**](https://s.click.aliexpress.com/e/_c4aTcrTz). **Keep your radio off**
1. Open **PowerShell window as Administrator**.
2. Run the following command make sure the fw and flashtool are in the same directory as powershell, (replace COM**x** with the right com port):
   ```powershell
   .\rt890-flash.exe -4d -p COMx -fw rt-4d-refw-beta39.bin
3. Hold PTT, turn on the radio and watch stuff happen.
