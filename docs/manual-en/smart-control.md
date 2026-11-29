# Smart Control

Smart Control uses notifications sent by smart-home shortcuts to control WiiM playback and volume or run Multi-Presets and Actions.

## Play preset 1 by voice

Say “Alexa, preset one.” An Alexa routine calls a scene in your smart-home app. Configure that scene to send the notification text copied from Flex4WiiM, F4W-PRESET-01-CURRENT in this example. When the rule matches, the target WiiM plays P1.

![From an Alexa request through a notification to preset 1 playing on WiiM](../manual-assets/images/7598.webp)

<a name="voice-control-283"></a>

## Step 1 Enable Smart Control

1.  Under Controller in Settings, tap Smart Control.

    ![Smart Control under Controller](../manual-assets/images/6498.webp)

2.  Turn on Enable Smart Control and tap Android notification access.

    ![Enable Smart Control and Android notification access](../manual-assets/images/6500.webp)

3.  Read how notifications from selected apps are used. To proceed, tap OPEN ANDROID SETTINGS and grant Flex4WiiM notification access. Tap Cancel to exit instead.

    ![Notification access explanation](../manual-assets/images/6502.webp)

<a name="rev-settings-2-1"></a>

## Step 2 Create a rule for preset 1

1.  Back in the app, choose the app that will send the notification under Notification app. The example uses Tapo.

    ![Choose the sending app under Notification app.](../manual-assets/images/6504.webp)

2.  Open Control target and tap Current device.

    ![Select Current device.](../manual-assets/images/6506.webp)

3.  Check that the target now reads Current device.

    ![Current device in the target field](../manual-assets/images/6508.webp)

4.  Open Action to run. Choices include presets, network streams, My Music, volume up/down and next track. Pause / Resume toggles playback, and Mute / Unmute toggles sound. Select WiiM presets here.

    ![Open Action to run.](../manual-assets/images/6512.webp)

5.  The operation now reads WiiM presets.

    ![WiiM presets in the operation field](../manual-assets/images/6510.webp)

6.  Under What to play, tap Choose an item.

    ![Choose an item under What to play](../manual-assets/images/6514.webp)

7.  Select a number from P1 to P12. Choose P1 in this example.

    ![Select a preset number from P1 to P12.](../manual-assets/images/6516.webp)

8.  Under Preferred playback destination you can select Last active device. Even with all rooms stopped, a follower just detached for independent use can play the preset (since 1.2.90).

    ![Last active device under Preferred playback destination](../manual-assets/images/6518.webp)

9.  Tap Copy to copy the notification text, then Save to save the rule. This example uses F4W-PRESET-01-CURRENT. Paste that exact text into the Tapo scene and configure it to send the notification.

    ![Copy the notification text and save the rule.](../manual-assets/images/6520.webp)

Call the Tapo scene from an Alexa routine. Say the phrase and check that playback starts.

<a name="rev-settings-2-2"></a>

## Step 3 Create a rule to raise volume by 10

1.  Choose Volume up under Action to run and enter 10 in Volume step. Running it at 50 raises the level to 60. Copy this rule’s notification text and save the rule.

    ![Volume up with Volume step set to 10](../manual-assets/images/6523.webp)

<a name="rev-settings-2-3"></a>

## Step 4 Review, edit or delete saved rules

1.  Rules appear at the bottom. The three rows shown are P1, raise volume by 10 and next track. Tap a row to edit it. Last result above the list shows the most recent outcome, here a completed P3 command.

    ![Saved rules at the bottom](../manual-assets/images/6525.webp)

2.  Tap Save after editing. Tap Delete to remove the selected rule or New routine to start another.

    ![Save your changes.](../manual-assets/images/6527.webp)

<a name="control-targets"></a>

## How does Smart Control choose a room?

**To always control the same room**, select its device or group name directly under Control target. A rule assigned to the bathroom operates there even when another room is playing.

**To follow the room where music is playing**, choose Current device. The app checks playback when the notification arrives, so one “preset one” rule can serve several rooms. For a group, it plays the leader’s P1.

| When the notification arrives             | Automatic                                                                                                                            | Last active device                                                                                                                                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| One room is playing                       | Controls the playing room.                                                                                                           | Also controls the playing room.                                                                                                                                                                        |
| Several rooms are playing                 | Skips the operation.                                                                                                                 | Controls the remembered room if it is playing. Otherwise skips the operation.                                                                                                                          |
| Start playback when all rooms are stopped | Uses the common leader if all saved groups share one. With no saved groups, starts playback if exactly one destination is available. | Uses the more recent of the last room explicitly selected and the last room observed starting playback. With no history, uses Automatic. If the remembered device is unavailable, skips the operation. |

How Current device chooses a playback destination

For example, with every room stopped, select the bathroom in Flex4WiiM and say “preset one.” With Last active device, P1 starts on the bathroom group’s leader. A routine screen refresh does not change the remembered room.

WiiM presets, saved network streams and My Music can start playback when all rooms are stopped. Volume and skip need a playing target. Pause / Resume can resume a target paused by this rule if the same setup can be confirmed.

Preferred playback destination may also list named devices. If exactly one room is playing, it takes priority even when you select a preferred destination.

## If Smart Control does not respond

### If Android will not grant notification access

If a Xiaomi device shows restricted settings, check where you obtained Flex4WiiM. If you trust the source, open its app info and enable Allow limited settings (outlined in orange), then return to Notification access and allow Flex4WiiM.

![Allow limited settings in Xiaomi app info](../manual-assets/images/7601.webp)

### If Smart Control stops working after an update

Check Flex4WiiM in Android’s Notification access settings. Turn it on if off. On some Xiaomi devices, switching it off and back on has restored operation even when it already appeared enabled.

### If notifications arrive late with the screen off

First check whether the smart-home app’s notification reaches Android’s notification shade. If delays occur only with the screen off, allow both the sending app and Flex4WiiM to run in the background. If needed, try Unrestricted in each app’s battery settings. Names vary by device.

[Previous: Notifications and widgets](widgets.md) · [Back to contents](../manual-en.md) · [Next: AI chat](ai-chat.md)
