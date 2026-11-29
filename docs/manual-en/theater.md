# Home theater & monitoring

Basic setup and automatic monitoring

Basic setup

<a name="topic-0"></a>

## Step 1 Create a group

Open Create group from the grid icon. Enter a group name and choose an icon colour. Select “Home theater” as the type, check the member devices, and choose the leader.

![Create a group](../manual-assets/figures/theater-1.png)

Numbers in this image

1.  1 Name: enter a name for the group.
2.  2 Colour: choose the group icon colour.
3.  3 Type: select Home theater.
4.  4 Check the member speakers, then choose the leader further down.

- In this example, “Bar” is the leader, with WiiM Sound Lite and WiiM Sound as rear speakers.
- Beforehand, configure the compatible home theater and surround speakers in WiiM Home.

<a name="topic-1"></a>

## Step 2 Activate the group

Set the rear speakers to their usual listening volume, then tap “Activate”. Wait for the operation to complete without closing the screen.

Tap

![Tap](../manual-assets/figures/theater-2.png)

![Activate the group](../manual-assets/figures/theater-3.png)

Numbers in this image

1.  1 Leader: select the device connected to the TV.
2.  2 Set rears to their usual levels, then tap Activate. The first setup also records baseline levels.

- Activation saves and connects the group. On first setup, normal volume and mute baselines are recorded for members other than the leader.
- After the completion message, stay on this screen and continue to volume correction and automatic monitoring below.

The screenshot still contains an instruction to save and reopen the editor. After successful activation, reopening is unnecessary: continue on the same screen.

<a name="topic-2"></a>

## Step 3 Set volume correction

Review the recorded normal volumes and, if needed, enter a surround-only volume offset for the rear speakers. Leave the value at 0 if no adjustment is needed.

![Set volume correction](../manual-assets/figures/theater-4.png)

Numbers in this image

1.  1 Check the success message and continue on the same screen.
2.  2 Review the recorded normal volume levels.
3.  3 Volume offsets: enter the required rear-speaker offsets. See the text for when they apply.
4.  4 Expand this section to configure automatic monitoring.
5.  5 Save: saves the basic setup and closes the screen.
6.  6 After configuring monitoring, use this button to save and start it.

- Example: a normal volume of 50 plus an offset of 10 results in 60.
- Volume corrections apply when automatic monitoring identifies HDMI audio as 5.1-channel. Manually selecting a group does not apply these corrections.
- For manual switching, tap the leader device icon to disconnect the group; tap the home theater group icon to reconnect it, then select the TV input.

Basic home theater setup is complete. Tap Save to finish without automatic monitoring, or continue with the settings below.

Automatic monitoring

<a name="topic-3"></a>

## Step 4 Choose the switching method

Expand “Automatic monitoring settings” and choose how the rear speakers behave when switching to stereo playback.

![Choose the switching method](../manual-assets/figures/theater-5.png)

Numbers in this image

1.  1 Switching method: choose Mute or Ungroup.
2.  2 Check the inputs that should use the rear speakers.
3.  3 Enable HDMI stereo/5.1 detection if required.
4.  4 Review advanced settings, long-running checks and screen-off guidance.
5.  5 Save the settings and start monitoring on this device.

- Mute: keeps the group connected and automatically mutes or unmutes rear speakers.
- Ungroup: disconnects the rear speakers for stereo playback and restores registered stereo pairs; the group reconnects for selected surround inputs.

<a name="topic-4"></a>

## Step 5 Configure inputs and options

Select the inputs on which the rear speakers should play. Checked inputs use the rears; unchecked inputs do not.

![Configure inputs and options](../manual-assets/images/2a707c4fc8d91e364d578c2e4087e72a75635e4bd63d4fbca494e3b7d57a0030.png)

- Optionally enable automatic stereo/5.1 detection using HDMI audio information.
- For the Mute method, Advanced settings can mute followers when stop or pause is detected.

<a name="topic-5"></a>

## Step 6 Save and start monitoring

Tap “Save and start automatic switching on this device”. If Android asks for notification permission, grant it and start again. A confirmation message appears.

![Save and start monitoring](../manual-assets/images/c5fb79e293bd34d837d4f8f35321d9f8824b8b53a484e6a0e26952e0f095f0bd.png)

- Monitoring continues in the background with the screen off.
- Manual playback, volume, input or group operations in this app stop monitoring.

<a name="topic-6"></a>

## Step 7 Start monitoring

When the “Background monitoring started” message appears, tap “Got it” to close it.

![Start monitoring](../manual-assets/images/224b41aeae57d0cfa4f63e96fcbadef039b0861a05fa88b11fe6666ef28080b7.png)

- Monitoring can continue while the screen is off. Android battery optimisation or other system restrictions may interrupt it.

<a name="topic-7"></a>

## Step 8 Control from notifications

Open the Android notification panel to check the monitoring status. Tap “Stop” to stop monitoring. After stopping, tap “Resume” to restart it.

![Control from notifications](../manual-assets/images/5bd611e1b8b34aff81f7123721b619269d5fe9ab681996f71d454627d3a20504.png)

- The notification can also show status and connection information.

<a name="topic-8"></a>

## Step 9 Use the Quick Settings tile

Open Android Quick Settings editing, find “Theater Monitor” and add it to the panel. Tap the tile to turn monitoring on or off.

![Use the Quick Settings tile](../manual-assets/images/ea9173327a16dc065bb475f1cc084740cb7118745564c2b556288a5e4f924e5b.png)

- The tile can be used without opening the app.
- Quick Settings editing differs by Android device.

<a name="manual-theater-beta"></a>

## Step 10 Manual home theater switching (beta)

Open the home theater group editor. Activate the group and record the normal follower volumes using the existing baseline controls. If you adjust those volumes, record them again. Configure the follower corrections, then use the separate Manual switching (beta) options and save.

![Manual home theater switching (beta)](../manual-assets/figures/theater-6.png)

1.  **1**Volume correction: enable this option to apply the recorded normal volume plus the saved correction. Repeated activation does not keep adding the correction. Volume stays within 0–100; linked pairs retain their recorded level difference.
2.  **2**Channels: enable this independently of volume correction. Channel-only operation does not require a volume baseline.
3.  **3**Choose Left (L), Right (R), or Stereo for every follower, then save the group.

Tap the saved group icon or recall one of its scenes. For scenes with playback content, the manual settings are applied after playback or the preset starts and the resulting group is verified. The editor’s Activate button and scheduled alarm recalls do not apply these options.

When leaving through this app, the changed fields are restored to the recorded normal volume and previous channels if the original group and device identities can still be verified. Later external changes are preserved. If another app or a preset has already changed the group, automatic restoration is not guaranteed.

Both options are off by default and separate from automatic monitoring. Manual activation does not wait for HDMI 5.1 detection. If the group changes or volume correction reports a missing baseline, record the normal volumes again. The feature remains beta; check actual follower levels and channel routing.

[Previous: Stereo pair](pair.md) · [Back to contents](../manual-en.md) · [Next: Playback status and controls](playback-overview.md)
