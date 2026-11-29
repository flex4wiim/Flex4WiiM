# Controller

Choose playback button positions and volume controls, and enable control from notifications or the home screen. Open Controller from the main screen gear.

<a name="topic-1"></a>

## Step 1 Choose where playback controls appear

Tap Transport position.

![The current position is Below.](../manual-assets/images/7526.webp)

Choose left, right, above or below. Below is checked in the example.

![Four positions for the playback controls](../manual-assets/images/7528.webp)

Example of the chosen playback control placement

![Example of the chosen playback control placement](../manual-assets/images/6bb2dda453fffb98aef493d597e4b0fcad1fbdbc4d7e50580ee385080e724888.png)

<a name="topic-2"></a>

## Step 2 Choose a volume control

Under Volume control choose Knob for a dial or Slider for a horizontal slider.

![Slider selected for volume](../manual-assets/images/7530.webp)

Examples of the knob and slider

![Examples of the knob and slider](../manual-assets/images/049cb1b2266cedbc0a990e918ce3596af0a0d25aa1b7d3d86bc7cfbd6ce3c4e3.png)

<a name="topic-3"></a>

## Step 3 Save direct volume levels

Save up to three frequently used volumes. The shared values shown are 35, 50 and 60. Blank fields hide their buttons.

![Shared direct volume settings](../manual-assets/images/7533.webp)

For device-specific settings, tap Device / group settings and choose a target.

![Target picker](../manual-assets/images/7535.webp)

Use common settings is enabled for the bedroom Amp. Turn it off to give that device its own values. Editing does not change playback volume. Tap a number on the card to apply it.

![Direct volume settings for the bedroom Amp](../manual-assets/images/7537.webp)

<a name="topic-4"></a>

## Step 4 Control playback and volume from the notification shade

Turn on Notification controls and allow Android notifications.

![Enable notification controls.](../manual-assets/images/7539.webp)

Open the notification shade and expand the Flex4WiiM notification. Check the device name before using playback or skip. Number buttons are saved direct volumes. Tap 35 to set 35%.

![Playback and direct volume controls in the expanded notification](../manual-assets/images/b16-expanded.webp)[Using notifications and widgets](widgets.md)

<a name="background-widgets"></a>

## Step 5 Use widgets while the app is closed

Enable Run widgets without opening the app (Beta) to run operations from the home screen. Progress appears in the widget and in a notification. The example shows the switch off.

![Background widget execution switch](../manual-assets/images/7541.webp)

<a name="smart-entry"></a>

## Step 6 Open Smart Control

Tap Smart Control to register notification sources and the operations their notifications trigger.

![Smart Control button](../manual-assets/images/7545.webp)[Set up Smart Control](smart-control.md)

<a name="playback-fade-304"></a>

## Step 7 Configure playback fades (experimental)

Choose fade-in on resume and fade-out on pause independently. Both are enabled in the example, with a three-second fade for a single speaker.

![Playback fade and group status settings](../manual-assets/images/7547.webp)

When you pause in the app, the volume fades down. Once the speaker confirms the pause, its original level is restored. On resume, the volume rises from 1 to the original level. You can enable each fade separately.

During LMS (Squeezelite) playback, pause and resume leave the volume alone, including in groups. Your saved fade settings apply again on other sources. Switching scenes or presets does not trigger a fade.

Choose 1–10 seconds for a single speaker. In a group, volume changes in steps about 0.3 seconds apart. Lower starting volumes need fewer steps. Groups support up to three speakers, including stereo pairs. Set the leader to at least 2 and no higher than any follower.

The fade window shows each speaker’s volume. If the fade stops early, close the window to keep the current levels, or pause and restore each speaker’s original volume. Volume only increases after the pause is confirmed.

Set a volume limit for each speaker in WiiM Home so that even a displayed volume of 100 is comfortable.

<a name="rev-settings-2-4"></a>

### Change volume gradually on pause and resume (experimental playback fades)

1.  Before starting, set a volume limit for each speaker in WiiM Home. Choose a limit that is comfortable even if the displayed volume reaches 100.

    ![Set the speaker volume limits in WiiM Home first.](../manual-assets/images/6462.webp)

2.  In Flex4WiiM, open Settings → Controller → Playback fade (experimental). Enable Fade in on resume, Fade out on pause, or both.

    ![Open Playback fade (experimental) in Controller.](../manual-assets/images/6462.webp)

3.  Enable Use with groups to apply fades to groups. Single-speaker fade duration sets the time for standalone playback, three seconds in the example.

    ![Enable Use with groups for group playback.](../manual-assets/images/6462.webp)

4.  Enable fade-out and pause a playing track in Flex4WiiM. Fading out appears as volume falls. Here 62 is the bedroom Amp’s level at that moment. Once pause is confirmed, the original level is restored.

    ![Pause a playing track with fade-out enabled.](../manual-assets/images/6464.webp)

5.  Enable fade-in and resume playback in Flex4WiiM. Fading in appears as the volume rises. In the group example, bedroom Amp, WS and AmpUltra are each at 1.

    ![Resume playback with fade-in enabled.](../manual-assets/images/6466.webp)

<a name="rev-settings-2-5"></a>

### If group volume restoration is pending

1.  Tap Check selected group status. If volume restoration is pending, select the affected group.

    ![Check selected group status button](../manual-assets/images/6462.webp)

2.  Open Review and restore volumes to check the proposed levels. Choose Keep current volumes to continue at the current levels.

    ![Review and restore volumes control](../manual-assets/images/6462.webp)

<a name="track-entry"></a>

## Step 8 Search for the current track

Choose the service under Search for the current track. Tap the full-screen magnifier to search for the current track on that service.

![Track search settings](../manual-assets/images/7543.webp)[Using track search](track-search.md)

[Previous: Theme](settings-1.md) · [Back to contents](../manual-en.md) · [Next: Alarms / Backup and restore](settings-4.md)
