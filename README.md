# PortaPack H4M boot splash collection

Eleven full-bleed boot screens for the PortaPack H4M running Mayhem. Four scenes show the Halo ringworld from a transport, a starfighter from Din Djarin’s hangar, the Master Sword from Link’s point of view, and Scorpion entering a firelit courtyard. The remaining seven screens cover Dune, Grand Theft Auto VI, Apex Legends, Call of Duty, PUBG, Free Fire and Fortnite.

![All eleven splash screens](previews/collection.png)

## Pick a file

| Directory | Contents | Intended use |
| --- | --- | --- |
| [PPSplash/Games](PPSplash/Games) and [PPSplash/MovieTv](PPSplash/MovieTv) | 11 device BMPs, 240 × 304, 218,934 bytes each | Test on the H4M and submit selected files upstream |
| [masters](masters) | 11 full-screen BMPs, 240 × 320, 230,454 bytes each | Keep the full display composition |
| [artwork](artwork) | Full-resolution PNG artwork for the four new scenes | Inspect the composition before LCD conversion |
| [previews](previews) | Lossless PNGs of the masters and the contact sheet | Browse the collection |

Each BMP uses a 40-byte Windows bitmap header, 24-bit uncompressed RGB and a palette that round-trips through RGB565. The 304-row edition trims eight rows at each end of the master. This preserves the proportions of the artwork.

## Try one on the H4M

Copy a device BMP into the SD card's `SPLASH/` folder. Open Mayhem's splash settings, enable **Show splash**, select the picture and restart the device. On a build with the file manager workflow, open the BMP there and select it as the current splash. Check framing, contrast and the legibility of the boot text. Record the Mayhem version and which images you saw at startup. A simulation of the Mayhem BMP reader reproduced all eleven device images pixel for pixel. A physical boot test is pending.

[Mayhem splash format and installation](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Create-a-custom-splash-screen) · [Mayhem settings](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Settings)

## Publication and credits

[Publishing guide](PUBLISHING.md) · [PR draft](PR_DRAFT.md) · [License scope](LICENSE.md) · [Image credits and franchise notices](CREDITS.md)

This is an unofficial fan project. The artwork was generated for this collection and converted to an RGB565-compatible palette. The four first-person and rear-view compositions have no lettering or signatures. The project’s documentation license and permissions for the artwork are described separately in LICENSE.md.

**Apex Legends.** This project is not endorsed by or affiliated with EA or its licensors.

**Halo.** Halo © Microsoft Corporation. The ringworld splash is independent fan artwork. It was generated for this collection and is not endorsed by or affiliated with Microsoft. [Xbox Game Content Usage Rules](https://www.xbox.com/en-US/developers/rules)

**Fortnite.** Portions of the materials used are trademarks and/or copyrighted works of Epic Games, Inc. All rights reserved by Epic. This material is not official and is not endorsed by Epic.

[Epic Fan Content Policy](https://legal.epicgames.com/epicgames/fan-art-policy)
