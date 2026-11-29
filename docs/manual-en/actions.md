# Actions (Beta)

<a name="guide-actions-0"></a>

## What is an action?

An Action runs device presets and group connection steps in a saved order with one tap. Here we build Turntable to set two follower volumes, connect the upstairs group and switch the leader to the turntable input.

<a name="actions-enable"></a>

## Step 1 Show the Actions section

In Settings → Layout, enable Actions (Beta) and return to the main screen.

![Actions (Beta) switch in Layout](../manual-assets/images/8967.webp)

<a name="guide-actions-1"></a>

## Step 2 Open the Action editor

Tap + at the top right of Actions.

![The + at the top right of Actions](../manual-assets/images/8965.webp)

<a name="rev-actions-1"></a>

## Step 3 Name it Turntable and add the upstairs group’s steps

Prepare the devices’ Multi-Presets first. Here WS and AmpUltra each store their room volume. The bedroom Amp stores the turntable input, such as Line In.

[Create a Multi-Preset](f4w-presets.md)

Enter Turntable in Name.

![Turntable creation screen](../manual-assets/images/8977.webp)

Under Device / group to add, select the upstairs group led by the bedroom Amp.

![The upstairs group is the target.](../manual-assets/images/8971.webp)

Tap Add steps on the left to generate steps for the group members.

![Add steps on the left](../manual-assets/images/8973.webp)

<a name="turntable-sequence"></a>

## Step 4 Configure the four steps

Starting at 1. Preset, set the following sequence. The leading number in each Preset field identifies the Multi-Preset to recall.

### 1. Set the volume for WS

For the first follower, WS, choose 6 · WS · WS under Preset.

![1. Set the volume for WS](../manual-assets/images/8979.webp)

### 2. Set the volume for AmpUltra

For the next follower, AmpUltra, choose 2 · AmpUltra · AmpUltra. Each follower’s volume comes from its own Multi-Preset.

![2. Set the volume for AmpUltra](../manual-assets/images/8981.webp)

### 3. Connect the upstairs group

Under 3. Connect group, check that Group is upstairs. This step connects the followers to the leader.

![3. Connect the upstairs group](../manual-assets/images/8983.webp)

### 4. Switch the bedroom Amp to the turntable input

For the final Preset, select the leader’s entry, 4 · Amp · bedroom Amp, to apply its saved input settings.

![4. Switch the bedroom Amp to the turntable input](../manual-assets/images/8986.webp)

<a name="guide-actions-2"></a>

## Step 5 Check the delay and save

Under Wait after each preset, choose the pause after applying a preset (1.5 seconds here). Check the order: WS, AmpUltra, connect upstairs, then bedroom Amp. Drag ≡ beside a step to reorder it. Tap Save at the bottom.

<a name="guide-actions-3"></a>

## Step 6 Run Turntable

Tap Turntable in Actions. The two followers are configured first, the group connects, then the bedroom Amp switches input. Play a record to hear the same music throughout the upstairs group at the saved volumes.

Hold the button to edit it. If execution stops midway, check which settings were already applied.

<a name="guide-actions-4"></a>

## Step 7 Run it with one tap from the home screen

Open Android’s widget list and add the Flex4WiiM 1×1 Action widget. Select the saved Turntable action. Its home-screen button runs the same four steps.

![Turntable Action 1×1 widget on the home screen](../manual-assets/images/8991.webp)

<a name="actions-from-scenes"></a>

## Add an Action from Scenes

You can also open the editor from the Actions tab in Scenes. Tap the dashed + tile at the end of the list.

![Dashed + next to the yellow all-rooms action](../manual-assets/images/8963.webp)

[Previous: Multi-Preset (Beta)](f4w-presets.md) · [Back to contents](../manual-en.md) · [Next: Shortcut settings](settings-3.md)
