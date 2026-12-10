# Echo Meter SPL

A single-page sound level meter for the Wildlife Acoustics Echo Meter Touch 2 Pro.

- **Live**: reads the Echo Meter as a USB microphone in Chrome (Android tablet or PC) and shows Fast level, Leq, Lmax, L90 and Lpeak in dB SPL, with a 30 s level trace and a live spectrum.
- **Record**: while Live is running, records up to 2 minutes of raw audio. The recording is measured when you stop and can be downloaded as a .wav (with the levels and live calibration stored in its GUANO metadata) plus a .csv of its 125 ms levels.
- **Recordings**: measures `.wav` files exported from the Echo Meter app.
- **Filter band**: adjustable low and high cut-offs, applied to both modes.
- **Calibration**: built-in offset from an Ultrasonic Calibrator recording (CAL mode, 48 dB SPL at 30 cm), plus live calibration and manual offsets.

Works offline after the first visit and can be installed as an app (Chrome menu: Install app, or Add to Home screen).

Everything runs in the browser. Readings, the log and calibrations are stored only in the browser of the device that made them; nothing is sent anywhere.

Open the published page: https://warwick33.github.io/echo-meter-spl/
