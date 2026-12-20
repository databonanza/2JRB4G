# ProEFI material — Nissan Skyline

This section collects ProEFI material for the R32/R33/R34 Skyline applications and RB-series context. Verify ECU type and firmware/application identity before using any file; a ProEFI GTR-labeled file is not automatically an RB26 file.

## Pro128 installation pinouts

- [R32/R33 Skyline GT-R Pro128 pinout, 1989–1998](pro128_1989-1998_nissan_skyline_gtr_r32-r33_rb26dett_pinout.pdf) — ProEFI's PDF labels this application RB26DETT.
- [R34 Skyline GT-R Pro128 pinout, 1999–2002](pro128_1999-2002_nissan_skyline_gtr_r34_pinout.pdf).
- ProEFI's [Instructions page](https://proefi.com/instructions/) also lists Pro128 entries for Skyline R32/R33 (1989–1998) and R34 (1999–2002).

## Production firmware and calibration search

- ProEFI's current [Vehicles page](https://proefi.com/vehicles/) lists a downloadable Pro128 package for the R35 GT-R, but it does not list R32/R33/R34 Skyline applications there. The R35 package [ADJGWAGTR.zip](https://proefi.com/download/ADJGWAGTR.zip) was accessible and contains `ADJGWA6ctGTR_PROD_hdr.pro128`, `ADJGWA6ctGTR.dll`, and `ADJGWA5zpGTR_GTR1300cc.xcal`. The website associates this package with R35 GT-R; it is not archived here as RB firmware.
- ProEFI's [Base Calibrations page](https://proefi.com/base-calibrations/) lists `ADJGWA_GTRBase` and links to `ADJGWAGTR_Base.xcal`. The linked file returned HTTP 403, and the Internet Archive CDX search returned no successful capture. Its model/year association is not stated on that page, so it is not treated as an RB calibration.
- ProEFI's public 240SX/Nissan Pro128 link `ADJGWA_5sf.zip` currently returns HTTP 404. The public R35 package does not establish that this older generic Nissan file was suitable for Skyline RB engines.
- I found no downloadable R32/R33/R34 Pro128 production `.pro128`/legacy `.srz` or RB-specific calibration in the public sources checked. ProEFI's official pinout PDFs are available, but they do not include the production firmware/application file.
- Public examples show ProEFI Pro128 being used with RB26 engines, including this [RB26 Pro128 dyno video](https://www.youtube.com/watch?v=WekEeFyTKBA) and a [MotorTrend R32 GT-R build](https://www.motortrend.com/reviews/1807-1996-nissan-skyline-gt-r-v-spec-you-should-see-my-other-car/). Neither source supplies a firmware package or calibration binary.

## Building and flashing

Use the shared [firmware update and ECU file build guide](../../../shared/proefi/Software-and-Firmware/firmware-update-build-ecu-file.md). The available ProEFI guides describe editing a calibration offline, merging it with the matching production file using **Create ECU File**, and then flashing the generated file. No RB-specific production file was recovered, so the shared steps do not make the R35 package a valid substitute.

## SHA-256 checksums

- `pro128_1989-1998_nissan_skyline_gtr_r32-r33_rb26dett_pinout.pdf`: `09b34667fefb976cedac055c77c142d4815020f24eeed35c8ed317d283adc315`
- `pro128_1999-2002_nissan_skyline_gtr_r34_pinout.pdf`: `dc8728a57e3c970a902ce545bfa462bd206121389dfc93b6de16cc4d7bee34d5`
