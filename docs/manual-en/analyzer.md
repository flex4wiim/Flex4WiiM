# Analyzer (Beta)

Audio analysis, meters, spectrum, DSP and loudness

<a name="topic-0"></a>

## Step 1 Enable the Analyzer section

![Analyzer screenshot, step 1](../manual-assets/images/86b03d269b0bcd52c0af71175033da63a45132c6848825d6d5c753540bd60a25.webp)

- Open the app settings and expand “Layout”.
- Check “Analyzer (Beta)” to display the section on the main screen.

<a name="topic-1"></a>

## Step 2 Analyzer screen

![Analyzer screenshot, step 2](../manual-assets/images/95640f6c2ca1f1a41c1bfd33c3adf2003bb418684f19ff54a8c10a9a04f36861.webp)

- The Analyzer analyzes source audio, not WiiM playback or DSP output.
- Turn on “Automatically follow the selected device” to follow a supported source.
- Choose “Choose audio file” to analyze a local audio file, or expand “Analyze radio streaming” to select a radio station.
- The Analyzer reads supported streams separately; availability and timing may differ from WiiM playback.

<a name="topic-2"></a>

## Step 3 Compact display

![Analyzer screenshot, step 3](../manual-assets/images/9280da0c1a6e6abe6318bb3cf870473c9b003862a94d4b1cea77436b9efaacb3.webp)

- Tap the square button in the upper right to hide the description and settings and enlarge the Analyzer.
- Tap the button again to return to the full display.
- Help (?) icons are hidden in compact mode.

<a name="topic-3"></a>

## Step 4 VU meter

![Analyzer screenshot, step 4](../manual-assets/images/00b16e6dbd1c94bed8aad54ab5504c3b6bce9a283b467a8eae171d1c4b13bd90.webp)

- Shows separate left and right VU meters.
- The area below displays the RMS level for left and right channels.
- The display uses smoothed RMS with a VU-style presentation, not standardized VU ballistics.

<a name="topic-4"></a>

## Step 5 Adjust VU meter sensitivity

![Analyzer screenshot, step 5](../manual-assets/images/ac0599d3547ccac033d857d9d5d636c9546710628ef59fd2e10bb7cfa6c4f773.webp)

- Use the “0 VU reference” slider to adjust meter sensitivity.
- The reference is expressed in dBFS RMS.

<a name="topic-5"></a>

## Step 6 Spectrum

![Analyzer screenshot, step 6](../manual-assets/images/2f19f3e981f6eb2150579031a65221f55440bec9e80d118f4d41a861ab5d8da5.webp)

- Shows real-time FFT frequency spectra for the left and right channels.
- Horizontal axis: frequency (Hz). Vertical axis: level (dBFS).
- Left and right are analyzed independently.

<a name="topic-6"></a>

## Step 7 Peak

![Analyzer screenshot, step 7](../manual-assets/images/a90f38c387c254b1f9b4259c612c75cbda3e999614cc8733bdb39201466a21ff.webp)

- Shows left and right peak levels.
- Displays the received-segment sample peaks for both channels.
- Shows the count of samples at or above 0 dBFS.

<a name="topic-7"></a>

## Step 8 DSP and headroom information

![Analyzer screenshot, step 8](../manual-assets/images/e15fc7f4d783bb5ade58ab061f73c085eb19a6fcebf21730937668a465178090.webp)

- Shows leader DSP settings and calculated theoretical headroom.
- Displays recommended volume limits and values based on readable DSP stages.
- These are estimates, not verified safety limits. They may vary by device or firmware.
- Auto Headroom and unavailable DSP stages are excluded from the calculation.

<a name="topic-8"></a>

## Step 9 Dynamics and loudness

![Analyzer screenshot, step 9](../manual-assets/images/cf9a36c9c1761dd0a30f1fd2ebb35cd934f47253d812a65676c9d2951d3dba29.webp)![Analyzer screenshot, step 9 detail](../manual-assets/images/22e4c4d85de6e7861f5377d7b000964b7795d881ffe8062581f555b744bbacf3.webp)

- Displays estimated dynamic range, crest factor, LUFS and true-peak indicators.
- Some indicators need about 60 seconds of measurement. Keep the Analyzer open and on the same source.
- The rolling 60-second figures are not whole-track measurements; TT DR is an experimental compatibility estimate.

## Notes

- Source analysis is separate from WiiM DSP output.
- Results depend on source availability, device capabilities and firmware.
- The Analyzer is a beta feature; measurements and DSP estimates are informational.

[Previous: Home Music Share](share.md) · [Back to contents](../manual-en.md) · [Next: Full-screen player basics](player.md)
