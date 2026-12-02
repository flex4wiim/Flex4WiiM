<a name="sc-intro"></a>

# Smart Control

Smart Control uses notifications sent by smart-home shortcuts to control WiiM playback and volume or run Multi-Presets and Actions. You can also start a routine on a schedule or with a button. A routine has one trigger and runs its actions in the order you set.

<a name="sc-voice-example"></a>

## Play preset 1 by voice

Say “Alexa, preset one.” An Alexa routine calls a scene in your smart-home app. Configure that scene to send the notification text copied from Flex4WiiM. When the notification matches, the target WiiM plays P1.

![From an Alexa request through a notification to preset 1 playing on WiiM.](../manual-assets/images/7598.webp)

*From an Alexa request through a notification to preset 1 playing on WiiM.*

To build this example, choose [Notification](#sc-notification) as the trigger and add P1 under [Choose music](#sc-music). At the end, tap **Copy notification text**, then **Save**. Paste the copied text into the notification sent by your smart-home scene. Each routine displays its own text. For the example shown here, [create the Tapo shortcut](#sc-tapo), then [connect a voice phrase to it in Alexa](#sc-alexa).

<a name="sc-contents"></a>

## In this chapter

- [Create a routine](#sc-start) and choose a trigger from [Schedule](#sc-schedule), [Notification](#sc-notification) or [Button](#sc-button).
- Choose an action from [Choose music](#sc-music), [Playback](#sc-playback), [Volume](#sc-volume), [Audio settings](#sc-audio), [Devices and groups](#sc-groups), [Saved setups](#sc-saved) or [Wait](#sc-wait).
- [Save a routine](#sc-finish), [manage routines from the Smart Control screen](#sc-overview) or [use buttons in sections and widgets](#sc-shortcuts).
- [Pick a random music tile](#sc-random) or [duplicate an action](#sc-action-cards).
- Set up a voice command with [a Tapo shortcut](#sc-tapo) and [an Alexa routine](#sc-alexa).
- [Troubleshoot Android notifications](#sc-troubleshooting).

<a name="sc-start"></a>

## Create a routine

On the main screen, tap the **house with a wireless signal** at the top right, just to the left of the gear. In the routine list, tap **+ Create routine** at the bottom right.

![The Smart Control icon on the main screen.](../manual-assets/images/smart-control/9101.webp)

*The Smart Control icon on the main screen.*

![The Create routine button below the routine list.](../manual-assets/images/smart-control/9107.webp)

*The Create routine button below the routine list.*

Enter a **Routine name** that you will recognize in the list. Turn on **Enable this routine** to make it available. Under **When**, choose one trigger. Use [Schedule](#sc-schedule) for a time or day, [Notification](#sc-notification) for a message from an app, or [Button](#sc-button) to start it yourself. If you previously used a scene alarm, use Schedule to set the time.

![A routine named Preset 1 with Enable this routine turned on.](../manual-assets/images/smart-control/9111.webp)

*A routine named Preset 1 with Enable this routine turned on.*

<a name="sc-schedule"></a>

## Start on a schedule

Under **When**, select **Schedule** and tap **Choose time**. Select the hour, then the minutes, and tap **Set**. You can also tap **Keypad** to enter the time in digits.

![Schedule selected, with the time set to 07:00 and Every day selected.](../manual-assets/images/smart-control/9109.webp)

*Schedule selected, with the time set to 07:00 and Every day selected.*

![Tap Set to confirm the time.](../manual-assets/images/smart-control/9123.webp)

*Tap Set to confirm the time.*

Under **Repeat on**, selected buttons are purple. Choose **Every day**, select individual weekdays, or clear Every day and all weekdays to run the routine just once. Check the schedule shown beneath the buttons.

![Monday through Friday selected for a weekday routine.](../manual-assets/images/smart-control/9125.webp)

*Monday through Friday selected for a weekday routine.*

![A one-time run scheduled for tomorrow at 07:00.](../manual-assets/images/smart-control/9127.webp)

*A one-time run scheduled for tomorrow at 07:00.*

Next, [add the actions](#sc-music). To skip a particular date after saving, use the [calendar](#sc-part2).

<a name="sc-notification"></a>

<a name="voice-control-283"></a>

## Start from a notification

In the Smart Control list, tap the **gear** at the top right. Turn on **Run from notifications**. Under **Android permissions**, tap **Notification access** and allow Flex4WiiM to read notifications from the apps you use for routines.

![The settings gear in the Smart Control list.](../manual-assets/images/smart-control/9146.webp)

*The settings gear in the Smart Control list.*

![Notification access opens the Android permission screen.](../manual-assets/images/smart-control/9115.webp)

*Notification access opens the Android permission screen.*

Return to Flex4WiiM and choose the **Default notification app**, such as Tapo. Tap **Back to routines**, then open the routine you are creating.

![Selecting the app that will send the notification.](../manual-assets/images/smart-control/9117.webp)

*Selecting the app that will send the notification.*

Under **When**, tap **Notification** and check the sending app. For the list icon, select **Smart Home** (house) or **Voice** (microphone). Both use a notification from the selected app as the trigger.

![A routine using Tapo notifications and the Smart Home icon.](../manual-assets/images/smart-control/9129.webp)

*A routine using Tapo notifications and the Smart Home icon.*

After adding your actions, [copy the notification text before saving](#sc-copy-notification).

<a name="sc-button"></a>

## Start with a button

Under **When**, choose **Button**. Below the **Actions** card, use **Image** and **Button color** to choose how the button will look.

![The image and color controls below Add action.](../manual-assets/images/smart-control/9131.webp)

*The image and color controls below Add action.*

Tap [Add action](#sc-music) to choose what the button does. Once saved, you can [run it from an app section or Android widget](#sc-shortcuts).

<a name="sc-music"></a>

<a name="rev-settings-2-1"></a>

## Add an action · Choose music

All three triggers use the same action picker. This example plays Release Radar on AmpUltra. In the routine editor, tap **Add action**. Choose **Choose music**, the musical note at the top left of the seven action types.

![Add action in the routine editor.](../manual-assets/images/smart-control/9133.webp)

*Add action in the routine editor.*

![Choose music in the action picker.](../manual-assets/images/smart-control/9150.webp)

*Choose music in the action picker.*

Under **Target**, select the device or group where the music should play. To always play in the same room, select that device or group by name.

![Choose music with 2F as the target. Random is off, so you can select one tile.](../manual-assets/images/smart-control/choose-music.webp)

*Choose music with 2F as the target. Random is off, so you can select one tile.*

<a name="sc-current-device"></a>

<a name="control-targets"></a>

### Let Current device choose the room

Choose **Current device** to let the routine pick a destination when it runs. Under **Preferred playback destination**, you can choose **Automatic** or **Last active device**. Playback and Volume also offer a destination preference when you select Current device.

![Automatic selected under Preferred playback destination.](../manual-assets/images/smart-control/9167.webp)

*Automatic selected under Preferred playback destination.*

![Last active device selected under Preferred playback destination.](../manual-assets/images/smart-control/9165.webp)

*Last active device selected under Preferred playback destination.*

| Playback when the routine runs | Automatic | Last active device |
| --- | --- | --- |
| One room is playing | Controls the playing room. | Controls the playing room. |
| Several rooms are playing | Skips the operation. | Controls the remembered room if it is playing. Otherwise skips the operation. |
| Starting playback when all rooms are stopped | Uses the common leader if all saved groups share one. With no saved groups, starts playback if exactly one destination is available. | Uses whichever room was more recently selected in the app or observed starting playback. With no history, uses Automatic. If the remembered device is unavailable, skips the operation. |

For example, with all rooms stopped, select the bathroom group in Flex4WiiM and say “preset one.” With **Last active device**, P1 starts on that group’s leader. Refreshing the routine screen does not change the remembered room. If you always want to control the bathroom, select the group by name under Target.

WiiM presets, saved network streams and My Music can start playback when all rooms are stopped. Volume and Next track need a playing target when using Current device. Pause / resume can resume a target paused by this routine if the app can confirm the same setup. If the destination list includes named devices, a single playing room still takes priority when using Current device.

<a name="sc-music-tile"></a>

### Choose playback settings and a music tile

Set **Shuffle** and **Repeat** if desired. **Keep current setting** leaves that setting as it is. Shuffle can be on or off. Repeat can be off, repeat all tracks or repeat one track.

![Shuffle options.](../manual-assets/images/smart-control/9139.webp)

*Shuffle options.*

![Repeat options.](../manual-assets/images/smart-control/9141.webp)

*Repeat options.*

For a fixed choice, leave **Random** off and tap one music tile. A border marks your selection. Tap **Add** at the bottom right. Back in the editor, the new card shows the music and target. Tap **Add action** to add another step, or [save the routine](#sc-finish).

![Release Radar selected, with shuffle off and repeat set to all tracks.](../manual-assets/images/smart-control/9143.webp)

*Release Radar selected, with shuffle off and repeat set to all tracks.*

![Release Radar appears in the action list, above Add action.](../manual-assets/images/smart-control/9148.webp)

*Release Radar appears in the action list, above Add action.*

<a name="sc-random"></a>

### Play a random tile from your selection

In **Choose music**, pick the target device or group, then tap **Random** beside **Shuffle** and **Repeat**. Random chooses which tile to start each time the action runs. Shuffle controls the order of tracks within the music that plays.

![Tap Random to turn on multiple selection.](../manual-assets/images/smart-control/random-button.webp)

*Tap Random to turn on multiple selection.*

Tap each tile you want to include. Selected tiles have a purple outline. Tap a selected tile again to remove it. Tap **Add** to keep the selection as a single action, then [save the routine](#sc-finish).

![Random is on. Nine WiiM preset tiles are selected for this action.](../manual-assets/images/smart-control/random-selection.webp)

*Random is on. Nine WiiM preset tiles are selected for this action.*

For example, select WiiM presets 1 through 12 to play one of those twelve presets each time. If there are at least two choices and Flex4WiiM can identify the last tile played on this target, it chooses a different one. If it cannot identify the previous tile, it picks from the full selection.

<a name="sc-action-cards"></a>

### Reorder, duplicate, disable or delete an action

Actions run from top to bottom. To change the order, press and hold the **three-line handle (≡)** on the left of a card, drag it up or down and release it where you want it.

![Drag the handle on the left to reorder. The vertical dots on the right open the action menu.](../manual-assets/images/smart-control/9229.webp)

*Drag the handle on the left to reorder. The vertical dots on the right open the action menu.*

Long-press the middle of an action card or tap its **vertical dots (⋮)**. Choose **Duplicate** to insert a copy with the same settings immediately below the original. Tap the copy to edit it independently. For example, duplicate a five-second wait, then change the duration of the second wait.

![The menu for a five-second Wait action. Duplicate copies this step.](../manual-assets/images/smart-control/action-duplicate.webp)

*The menu for a five-second Wait action. Duplicate copies this step.*

Choose **Disable** to skip that action while keeping it in the routine. Tap **Disabled** on the right of the card to enable it again. **Delete** removes this one action. **Cancel** closes the menu. Save the routine after making changes.

<a name="sc-playback"></a>

## Add an action · Playback

Tap **Add action → Playback**, select the target and choose one command. If you use **Current device**, check the [destination preference](#sc-current-device). Tap **Add**.

![The Playback action in the upper-right corner of the picker.](../manual-assets/images/smart-control/9152.webp)

*The Playback action in the upper-right corner of the picker.*

![The four commands below the playback destination.](../manual-assets/images/smart-control/9169.webp)

*The four commands below the playback destination.*

| Command | What it does |
| --- | --- |
| Stop | Stops playback on the target. |
| Resume | Resumes playback. |
| Pause / resume | Pauses music that is playing, or resumes music that is paused. |
| Next track | Skips to the next track. |

<a name="sc-volume"></a>

<a name="rev-settings-2-2"></a>

## Add an action · Volume

Tap **Add action → Volume**, choose the target device or group, and tap **Actions** to choose a volume command.

![The speaker icon opens Volume.](../manual-assets/images/smart-control/9155.webp)

*The speaker icon opens Volume.*

![Set volume with a target of 40% on AmpUltra.](../manual-assets/images/smart-control/9171.webp)

*Set volume with a target of 40% on AmpUltra.*

![The six available volume commands.](../manual-assets/images/smart-control/9173.webp)

*The six available volume commands.*

| Command | What it does |
| --- | --- |
| Set volume | Sets the volume to the level you enter. |
| Volume up | Adds the amount you enter. A change of 10 raises 40 to 50. |
| Volume down | Subtracts the amount you enter. A change of 10 lowers 40 to 30. |
| Mute | Silences the target. |
| Unmute | Restores sound. |
| Toggle mute | Switches between muted and unmuted each time the action runs. |

For **Set volume**, tap **Target volume**. For **Volume up** or **Volume down**, tap the field for the amount to change. Enter the number on the keypad, tap **Done**, then add the action.

![Enter 40 on the keypad and tap Done.](../manual-assets/images/smart-control/9175.webp)

*Enter 40 on the keypad and tap Done.*

To change the volume of a group, it must already be grouped. If the routine should also switch to that group, put [Devices and groups](#sc-groups) before the Volume action.

<a name="sc-audio"></a>

## Add an action · Audio settings

Tap **Add action → Audio settings** and choose the target device. Select the setting you want to change, choose its value, then add the action. The available settings depend on the model.

![The sliders icon opens Audio settings.](../manual-assets/images/smart-control/9157.webp)

*The sliders icon opens Audio settings.*

**Input** switches the source. **Output** switches the output where supported. **EQ** controls equalizer settings, and **Sub out** controls the subwoofer output on compatible devices. Both examples below show the Input tab.

![AmpUltra offers Input, EQ and Sub out. HDMI ARC is one of its inputs.](../manual-assets/images/smart-control/9177.webp)

*AmpUltra offers Input, EQ and Sub out. HDMI ARC is one of its inputs.*

![The Pro shown here offers Input, Output and EQ.](../manual-assets/images/smart-control/9179.webp)

*The Pro shown here offers Input, Output and EQ.*

<a name="sc-groups"></a>

## Add an action · Devices and groups

Tap **Add action → Devices and groups**. Under **Target**, choose an individual device to use on its own, or choose a saved group to switch to that group. For a group, check the leader and members shown below the selector, then tap **Add**.

![The chain icon opens Devices and groups.](../manual-assets/images/smart-control/9159.webp)

*The chain icon opens Devices and groups.*

![Selecting All rooms switches to this group when the action runs.](../manual-assets/images/smart-control/9181.webp)

*Selecting All rooms switches to this group when the action runs.*

<a name="sc-saved"></a>

## Add an action · Saved setups

Tap **Add action → Saved setups** to run a saved setup as one step in your routine. Each tile shows its name and type. Tap the tile you want, then tap **Add**.

![The four-square icon opens Saved setups.](../manual-assets/images/smart-control/9161.webp)

*The four-square icon opens Saved setups.*

![Choose one of your existing Multi-Presets or Actions.](../manual-assets/images/smart-control/9183.webp)

*Choose one of your existing Multi-Presets or Actions.*

<a name="sc-wait"></a>

## Add an action · Wait

Use **Add action → Wait** to leave a gap between two actions. Tap **Hours**, **Minutes** or **Seconds**, enter the value and tap **Set** for each field. The total wait can be from **1 second to 4 hours**. For a five-second wait, leave hours and minutes at 00 and set seconds to 5. Check the total and tap **Add**.

![The hourglass icon opens Wait.](../manual-assets/images/smart-control/9163.webp)

*The hourglass icon opens Wait.*

![The three fields let you set hours, minutes and seconds separately.](../manual-assets/images/smart-control/9185.webp)

*The three fields let you set hours, minutes and seconds separately.*

![Hours can be set up to four.](../manual-assets/images/smart-control/9187.webp)

*Hours can be set up to four.*

![Five entered in the Seconds field.](../manual-assets/images/smart-control/9189.webp)

*Five entered in the Seconds field.*

<a name="sc-wait-manual"></a>

### If you change playback during a wait

After adding a Wait action, find **If you stop playback or choose other music in the same room during a wait** in the routine editor. Tap the field to choose how this run should respond.

![The manual playback setting in the routine editor.](../manual-assets/images/smart-control/9222.webp)

*The manual playback setting in the routine editor.*

![The two choices for this run.](../manual-assets/images/smart-control/9224.webp)

*The two choices for this run.*

| Choice | If you stop playback or choose other music in that room |
| --- | --- |
| End this run | Ends the current run and skips its remaining actions. |
| Continue as scheduled | Waits for the timer to finish, then goes on to the next action. |

<a name="sc-finish"></a>

## Save the routine

Check the routine name, trigger and action order before saving.

<a name="sc-copy-notification"></a>

### Copy the text for a notification routine

After choosing the sending app and adding your actions, tap **Copy notification text** at the bottom. The text shown belongs to this routine. When the button changes to **Copied ✓**, you can tap **Save**. Paste the copied string into the message that your chosen app will send. If you chose Tapo, follow [Create the Tapo shortcut](#sc-tapo).

![Tap the highlighted Copy notification text button.](../manual-assets/images/smart-control/9214.webp)

*Tap the highlighted Copy notification text button.*

![Copied ✓ appears and Save becomes available.](../manual-assets/images/smart-control/9212.webp)

*Copied ✓ appears and Save becomes available.*

<a name="sc-manual-button"></a>

### Also show a manual button

If you also want to start a scheduled or notification routine yourself, turn on **Also show a manual button** before saving. You can then run it either from its usual trigger or from a [section or widget button](#sc-shortcuts).

![Also show a manual button switched on.](../manual-assets/images/smart-control/9227.webp)

*Also show a manual button switched on.*

<a name="sc-saved-routine"></a>

### Check the saved routine

For a schedule or button routine, tap **Save** when the name and actions are ready. In the Smart Control list, check the routine name, trigger and step count.

![Morning music is enabled and runs one action every day at 07:00.](../manual-assets/images/smart-control/9191.webp)

*Morning music is enabled and runs one action every day at 07:00.*

<a name="sc-tapo"></a>

## Create the Tapo shortcut

Use this shortcut to send the notification that starts your Flex4WiiM routine. On the Android device running Flex4WiiM, select **Tapo** as the [notification source](#sc-notification), add the actions you want, then tap [Copy notification text and Save](#sc-copy-notification).

**1. Open the shortcut editor.** In the Tapo app, open the **Smart** tab and tap **+** at the top right.

![Open Smart in the bottom bar.](../manual-assets/images/smart-control/tapo-smart.webp)

*Open Smart in the bottom bar.*

![Tap the plus button on the Smart screen.](../manual-assets/images/smart-control/tapo-add.webp)

*Tap the plus button on the Smart screen.*

Under **Add Smart Action**, select **Shortcuts**. On **New Shortcut**, tap **Add Action**.

![Select Shortcuts.](../manual-assets/images/smart-control/tapo-shortcuts.webp)

*Select Shortcuts.*

![Add the first action to the shortcut.](../manual-assets/images/smart-control/tapo-add-action.webp)

*Add the first action to the shortcut.*

**2. Enter the notification message.** Choose **Send Me Notifications** and paste the entire notification text you copied from your own Flex4WiiM routine. Keep the numbers, spaces and hyphens exactly as copied.

![Choose Send Me Notifications.](../manual-assets/images/smart-control/tapo-notification-action.webp)

*Choose Send Me Notifications.*

![The message field contains the text copied from Flex4WiiM.](../manual-assets/images/smart-control/tapo-message.webp)

*The message field contains the text copied from Flex4WiiM.*

**3. Name the shortcut.** Once **Send notification** appears under **Actions**, tap **Create**. Under **Custom Name & Icon**, tap **Name and Icon**.

![Review the notification text under Actions, then tap Create.](../manual-assets/images/smart-control/tapo-create.webp)

*Review the notification text under Actions, then tap Create.*

![Open Name and Icon to set the name Alexa will display.](../manual-assets/images/smart-control/tapo-custom-name.webp)

*Open Name and Icon to set the name Alexa will display.*

In this example, paste the same text into **Name** so you can recognize it in Alexa’s scene list. Choose an icon and tap **Done**. Set **Show on Home Page** as you prefer, then tap **Save**.

![The example uses the notification text as the shortcut name.](../manual-assets/images/smart-control/tapo-done.webp)

*The example uses the notification text as the shortcut name.*

![Save the named shortcut. Home page display is off in this example.](../manual-assets/images/smart-control/tapo-save.webp)

*Save the named shortcut. Home page display is off in this example.*

To check the connection, tap the saved shortcut in Tapo. Its notification should start the matching Flex4WiiM routine. To run it by voice, continue with [the Alexa setup](#sc-alexa).

<a name="sc-alexa"></a>

## Run the Tapo shortcut by voice with Alexa

With your Tapo account linked to Alexa, the [shortcut you saved in Tapo](#sc-tapo) appears in Alexa under **Scenes**. Choose a short phrase you will remember to trigger it. The example uses “Preset one” to start WiiM preset 1 in all rooms.

**1. Create a voice trigger.** In the Alexa app, open **Routines** and tap **+**. On **New Routine**, tap **Add an event** under **WHEN**.

![Start a routine from the plus button in Your Routines.](../manual-assets/images/smart-control/alexa-new.webp)

*Start a routine from the plus button in Your Routines.*

![Add the event that will start the routine.](../manual-assets/images/smart-control/alexa-event.webp)

*Add the event that will start the routine.*

Select **Voice**. Enter your phrase, such as “Preset one.” To use other phrases for the same routine, tap **Add another phrase**.

![Choose Voice as the event.](../manual-assets/images/smart-control/alexa-voice.webp)

*Choose Voice as the event.*

![Use Add another phrase to enter alternative wording.](../manual-assets/images/smart-control/alexa-phrases.webp)

*Use Add another phrase to enter alternative wording.*

Tap **Next** to keep the phrases. Back on the routine screen, tap **Add an action** under **ALEXA WILL**.

![The example accepts “Preset one,” “Number one” or “One.”](../manual-assets/images/smart-control/alexa-next.webp)

*The example accepts “Preset one,” “Number one” or “One.”*

![Add the action that Alexa will run when it hears any of the phrases.](../manual-assets/images/smart-control/alexa-add-action.webp)

*Add the action that Alexa will run when it hears any of the phrases.*

**2. Choose the Tapo scene.** In the action list, tap **Smart Home**, then **Scenes**.

![Choose Smart Home in the list of actions.](../manual-assets/images/smart-control/alexa-smart-home.webp)

*Choose Smart Home in the list of actions.*

![Open Scenes.](../manual-assets/images/smart-control/alexa-scenes.webp)

*Open Scenes.*

Choose the scene with the name you saved in Tapo. Check the name on the **Confirm** screen and tap **Add**.

![Select the scene that matches the Tapo shortcut name.](../manual-assets/images/smart-control/alexa-select-scene.webp)

*Select the scene that matches the Tapo shortcut name.*

![Tap Add to include this scene in the Alexa routine.](../manual-assets/images/smart-control/alexa-confirm.webp)

*Tap Add to include this scene in the Alexa routine.*

**3. Save and try it.** If you want Alexa to speak after it calls the scene, tap **Add another action** and choose **Alexa Says**. The example adds “Playing Preset 1” after the scene and uses **The device you speak to** under **Hear Alexa from**. The spoken response is optional.

![The Tapo scene is the first action. The arrow points to the optional spoken response.](../manual-assets/images/smart-control/alexa-save.webp)

*The Tapo scene is the first action. The arrow points to the optional spoken response.*

Tap **Save**, then say “Alexa, preset one.” Alexa runs the scene, Tapo sends the notification, and Flex4WiiM runs the actions you saved for that notification.

<a name="sc-overview"></a>

## The Smart Control screen

The callouts in the image match the numbered controls below.

![The Smart Control screen with controls numbered 1 to 10.](../manual-assets/images/smart-control/9104.webp)

*The Smart Control screen with controls numbered 1 to 10.*

- [① Run history](#sc-part1) · [② Calendar](#sc-part2) · [③ Settings and backup](#sc-part3)
- [④ Filter and sort](#sc-part4) · [⑤ Routine card](#sc-part5) · [⑥ Run now](#sc-part6)
- [⑦ Disabled routines](#sc-part7) · [⑧ Enable a routine](#sc-part8) · [⑨ Multi-Presets and Actions](#sc-part9) · [⑩ Create routine](#sc-part10)

<a name="sc-part1"></a>

### ① Run history

Tap the list icon to see when each routine ran, how it started and whether it succeeded. Tap a row to expand it and see the steps and finish time.

![The expanded entry shows a successful scheduled run with one Play music step.](../manual-assets/images/smart-control/9195.webp)

*The expanded entry shows a successful scheduled run with one Play music step.*

<a name="sc-part2"></a>

### ② Calendar

To skip one or more scheduled runs, select their dates on the calendar, then tap **Review routines**. Use the arrows to move between months.

![The month view with arrows for the previous and next month.](../manual-assets/images/smart-control/9197.webp)

*The month view with arrows for the previous and next month.*

![December 1 and 2 selected for review.](../manual-assets/images/smart-control/9200.webp)

*December 1 and 2 selected for review.*

Choose **Skip**, switch on the runs you want and tap **Skip selected runs**. To undo this, select the same dates, choose **Restore**, select the runs and tap **Restore selected runs**. You can choose runs individually or use **Select all**.

![Selecting the 07:00 Morning music runs to skip.](../manual-assets/images/smart-control/9202.webp)

*Selecting the 07:00 Morning music runs to skip.*

![Restoring those runs to the schedule.](../manual-assets/images/smart-control/9204.webp)

*Restoring those runs to the schedule.*

<a name="sc-part3"></a>

### ③ Settings and backup

Tap the gear to open settings. The [notification trigger instructions](#sc-notification) cover notification access. Under **Backup**, use **Export** to save a copy or **Import** to restore one.

![The Backup panel in Smart Control settings.](../manual-assets/images/smart-control/9206.webp)

*The Backup panel in Smart Control settings.*

| Where to back up | What it saves and restores |
| --- | --- |
| Smart Control settings | Saves routine names, triggers and actions, dates marked to skip, and the default notification app. Import replaces the current routines. Restored routines are disabled until you enable them. |
| Main app settings | Can also include registered devices and groups, Multi-Presets, Actions and display settings. Use this for a device move when you want to bring related settings across. You can choose which items to restore. |

<a name="sc-part4"></a>

### ④ Filter and sort

Tap **Filter and sort**. Use **Target** to filter by device or group, **When** to filter by trigger, and **Filter by icon** to show Clock, Smart Home, Voice or Button routines. Under **Sort by**, choose creation order, name or last update, then tap **Apply**. Set each filter to **All** to see the full list again.

![The target, trigger, icon and sort options.](../manual-assets/images/smart-control/9208.webp)

*The target, trigger, icon and sort options.*

<a name="sc-part5"></a>

<a name="rev-settings-2-3"></a>

### ⑤ Routine card

Tap a card to edit the routine. Long-press the card to see its steps in execution order. Dimmed steps marked **Disabled** will be skipped. The **Disable** and **Delete** buttons at the bottom apply to the whole routine.

![The Preset 1 routine with steps 5 and 9 disabled.](../manual-assets/images/smart-control/9210.webp)

*The Preset 1 routine with steps 5 and 9 disabled.*

To use the same settings as a starting point, [duplicate the routine](#sc-manage-routine).

<a name="sc-manage-routine"></a>

### Duplicate or delete a saved routine

Tap a saved routine to open **Edit routine**. Tap the **horizontal three dots (…)** in the upper-right corner to open **Manage routine**. Check the name at the top of the dialog.

![The three-dot menu in the top-right corner of Edit routine.](../manual-assets/images/smart-control/9236.webp)

*The three-dot menu in the top-right corner of Edit routine.*

![Manage routine for Voice, with Duplicate and edit and Delete.](../manual-assets/images/smart-control/9234.webp)

*Manage routine for Voice, with Duplicate and edit and Delete.*

**Duplicate and edit** opens a copy with the original settings. Change the name or actions, switch on **Enable this routine** when you want to use it and save. **Delete** asks you to confirm deletion of the whole routine. To copy or remove one step, use the [action card menu](#sc-action-cards).

<a name="sc-part6"></a>

### ⑥ Run now

Tap the **play button (▶)** on the right of an enabled routine to run it immediately.

<a name="sc-part7"></a>

### ⑦ Disabled routines

Disabling a routine moves its card to **Disabled**. The dimmed card still shows its name, trigger and step count.

<a name="sc-part8"></a>

### ⑧ Enable a routine again

Tap **Disabled** on the right of the card. The routine becomes active and its card moves back to **Enabled**.

<a name="sc-part9"></a>

### ⑨ Multi-Presets and Actions

Expand **Multi-Presets and Actions** below the routine list. Your existing Multi-Presets and Actions appear here. Select one to edit its settings.

<a name="sc-part10"></a>

### ⑩ Create routine

Tap **+ Create routine** at the bottom right to [create a new routine](#sc-start).

<a name="sc-shortcuts"></a>

## List icons, section buttons and widgets

The icon on the left of each routine card identifies the trigger or the type of notification you assigned.

![The four rows show the clock, button, smart home and microphone icons in order.](../manual-assets/images/smart-control/9216.webp)

*The four rows show the clock, button, smart home and microphone icons in order.*

| List icon | How the routine starts |
| --- | --- |
| Clock | Schedule. Runs at the time you set. |
| Tapping finger | Button. Runs when you tap its button. |
| House with a wireless signal | Notification. Uses the Smart Home list icon and waits for the selected app’s notification. |
| Microphone | Notification. Uses the Voice list icon and also waits for the selected app’s notification. |

<a name="sc-section-button"></a>

### Run from a section or widget

Saving a button routine adds a button to supported sections such as **Home Control**, **Multi-Presets** and **Actions**, and to their corresponding Android list widgets. Tap the button to run an enabled routine.

![All room shown in Home Control with its chosen image and button color.](../manual-assets/images/smart-control/9218.webp)

*All room shown in Home Control with its chosen image and button color.*

<a name="sc-hide-button"></a>

### Reorder or hide a button

Tap the **sort icon (⇅)** in the section heading. In **Order and button colors**, drag the **three-line handle (≡)** up or down to reorder a button. Turn off its switch on the right to hide it in that section and its corresponding widget. Turn the switch back on to show it again.

![Preset 1 is visible. All room is hidden.](../manual-assets/images/smart-control/9220.webp)

*Preset 1 is visible. All room is hidden.*

Hiding a button changes where it appears. To pause the routine itself, [long-press its card in the routine list](#sc-part5) and choose **Disable**.

<a name="sc-troubleshooting"></a>

## If Smart Control does not respond

<a name="sc-android-access"></a>

### If Android will not grant notification access

If a Xiaomi device shows restricted settings, check where you obtained Flex4WiiM. If you trust the source, open its app info and enable Allow limited settings (outlined in orange), then return to Notification access and allow Flex4WiiM.

![Allow limited settings in Xiaomi app info.](../manual-assets/images/7601.webp)

*Allow limited settings in Xiaomi app info.*

<a name="sc-after-update"></a>

### If Smart Control stops working after an update

Check Flex4WiiM in Android’s Notification access settings. Turn it on if off. On some Xiaomi devices, switching it off and back on has restored operation even when it already appeared enabled.

<a name="sc-screen-off"></a>

### If notifications arrive late with the screen off

First check whether the smart-home app’s notification reaches Android’s notification shade. If delays occur only with the screen off, allow both the sending app and Flex4WiiM to run in the background. If needed, try Unrestricted in each app’s battery settings. Names vary by device.

[Previous: Notifications and widgets](widgets.md) · [Back to contents](../manual-en.md) · [Next: AI chat](ai-chat.md)
