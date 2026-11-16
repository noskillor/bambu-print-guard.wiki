# FAQ

**Does it need a GPU or a cloud service?**
No. The model runs on the CPU (~0.35 s per image on 2 cores of an older Intel Core i5). Nothing leaves your network.

**Does it cost anything?**
No – everything is open source and local.

**Which printers?**
Tested with the **P1S**. Others (X1C, P1P, A1, A1 mini) should work as long as ha-bambulab provides a
camera entity and a print status sensor. Reports welcome as an [issue](https://github.com/noskillor/bambu-print-guard/issues).
In principle any printer with a camera and a status sensor in Home Assistant works.

**Does it work in LAN-only mode?**
It is **made for it**: LAN-only mode with **Developer mode** enabled. Developer mode is needed for the
*Pause* / *Resume* buttons, otherwise the printer ignores commands from Home Assistant.
Cloud-connected printers are untested.

**Do I get alerts when I'm not at home?**
The push notification always arrives. The **image** in it and the **dashboard** opened by tapping are
loaded from your Home Assistant, so you need remote access – tested with **Home Assistant Cloud**
(Nabu Casa); other remote access (VPN, reverse proxy, Tailscale) works the same way.

**Will it pause my print automatically?**
No, by design. You get a notification and decide yourself with the *Pause* button.

**Doesn't Bambu have its own spaghetti detection?**
On some models/firmwares, partly via the cloud. bambu-print-guard is local, works in LAN-only mode,
tells you the layer and Z height and lives in Home Assistant.

**How fast is an alert?**
~20–40 s after the failure is visible with the default settings (10 s interval, 3 of 4 frames).

**Can I use a webcam instead of the printer camera?**
Yes – any Home Assistant camera entity works; a better camera often gives better results.

**Why does the guard need a Home Assistant token at all?**
To read the printer status and the camera image. A non-admin user is enough.

**Why isn't Obico included?**
Obico is AGPL-3.0 licensed and a separate project. The ML container is built on your machine from Obico's
official repository, so this project stays MIT and never redistributes Obico code or model files.

**Is this an official Bambu Lab or Obico project?**
No.
