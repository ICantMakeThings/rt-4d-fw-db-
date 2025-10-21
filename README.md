# RT-4D Firmware Archive

This repository is intended as a **Archive** for the RT-4D firmware that was previously available on GitHub but has since been removed, and for flashing instructions + other links.  

Want a RT-4D? Get one on [Aliexpress](https://s.click.aliexpress.com/e/_oDHzRqg) (referral link)

I also have a [Post on my website](https://icmt.cc/p/comparing-the-dm-1701-with-opengd77-with-the-rt-4d-/-dm-uv4r-with-modded-firmware/) comparing it to a similarly priced DMR radio (DM1701), But that one has [OpenGD77](https://www.opengd77.com/archive/index.html)

## Firmware & CPS

- **Flashing Video Guide:** [YouTube](https://www.youtube.com/watch?v=W1mcqlKWJXw)  
- **Flasher Tool:** [rt890-flash-rs releases](https://github.com/bricky149/rt890-flash-rs/releases)  
- **DMR Firmware:** [Download Link](https://cdn.shopify.com/s/files/1/0564/8855/8800/files/RT-4D_20250916_b65502d3-a976-4ad1-a66a-257663f37dba.zip?v=1758015875)  
- **CPS (Radio Programming Software):** [Download Link](https://cdn.shopify.com/s/files/1/0564/8855/8800/files/RT-4D_CPS_V1_24_250530.zip?v=1748596537)  
*I will have the exe's here aswell, in case...*

## Disclaimer

This repo is **not affiliated** with DualTachyon.

Just Archiving it since I think its great FW that no longer is hosted.

Remember this is beta fw, its unlikely but possible to brick your radio.

I've used beta39 and works great. but I'm also hosting beta40 and wip. cannot guarantee stability with them.

Please dont make issues on this repo expecting fixes, but I might make a known bugs tab.

## Flashing

**winwoows only :< (Windows OS)**

Backup fw (Optional):
1. Connect your radio via a [**Kenwood-K Programing Cable**](https://s.click.aliexpress.com/e/_c4aTcrTz).  
2. Open **PowerShell window as Administrator**.  
3. Navigate to the folder containing `rt890-flash.exe`.  
4. Run the following command (replace COM**x** with the right com port):
   ```powershell
   .\rt890-flash.exe -4d -p COMx -o backup-name
   ```
5. Wait like 5 mins
