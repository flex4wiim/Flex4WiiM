# Device registration

Connect Android to the same home network as your WiiM and check the device name in WiiM Home. Use Discover devices for a new registration or Recover device addresses if a registered device’s IP address has changed.

<a name="topic-0"></a>

## Step 1 Open Add device

Tap the + button at the top of the main screen to open Add device.

![Screenshot: Open Add device](../manual-assets/images/cc36fa10ff9ff4e69b61e6941b7d1cd0a9cc4cca1c8ec8af3de2a7096fb043b1.jpg)

<a name="topic-2"></a>

## Step 2 Discover devices

Tap Discover devices, the left button below. It works for a single WiiM and for grouped devices without disconnecting the group. Scroll through the results.

![Add Device shows discovery on the left and address recovery on the right.](../manual-assets/images/6853.webp)

![Screenshot: Discover devices](../manual-assets/images/e33010c896053d8dae5148451661183d90ebe8b518bb7413360190714e716438.jpg)

<a name="topic-3"></a>

## Step 3 Open bulk registration

In the discovered-device list, tap “Add multiple devices”. This opens the bulk registration screen.

![Screenshot: Open bulk registration](../manual-assets/images/8380286b444efd5b10b3733127929129e5e4fa13eead8db1000bbfdfffbc225a.jpg)

<a name="topic-4"></a>

## Step 4 Review the devices

For each device, check the WiiM Home name, model, discovered name and IP address against WiiM Home. The WiiM Home name is prefilled when available. Optionally edit the name and icon color. Uncheck devices you do not want to register. These name changes apply only inside Flex4WiiM.

![Screenshot: Review the devices](../manual-assets/images/830fb165722e498be548e423078ec2ae8e0d0df5ffd61d9eef2d450eb917c3f9.jpg)

<a name="topic-5"></a>

## Step 5 Confirm trust and add devices / groups

Optionally check “Import persistent groups from WiiM Home” to import ordinary persistent groups and create group icons. Stereo pairs and home theaters are excluded. After verifying the selected devices, check “I have checked that the selected devices are my WiiM speakers.” Then tap “Trust and add N devices” or, if importing groups, “Add devices and import groups”. Registration and initial trust approval are handled together.

![Screenshot: Confirm trust and add devices / groups](../manual-assets/images/3cd029d13094258cbaa18b34a26d16e855c62ce719b1a565770c7a94f1c7d4c5.jpg)

[Import only the groups for devices you already registered](bulk.md#topic-3)

<a name="topic-1"></a>

## Step 6 Register one device manually

If discovery misses a device, enter the name and IP address shown in WiiM Home and choose an icon color. Verify the address in WiiM Home, check the confirmation box, then tap Trust and add. A device icon appears. Discovery preserves a name you entered yourself.

![Enter the name and IP address, check the box and tap Trust and add.](../manual-assets/images/6853.webp)

<a name="recover"></a>

## Step 7 When a registered device’s IP address changes

### ① Open Recover device addresses

If a previously working WiiM is unreachable and WiiM Home shows a different address, tap +, then Recover device addresses to the right of Discover devices.

![Recover device addresses is at the top right.](../manual-assets/images/6853.webp)

### ② Search for registered devices

Tap Save backup if you want a copy of the settings first. Tap Search to find registered WiiMs by device ID.

![The recovery screen before searching, with Save backup and Search in the center](../manual-assets/images/6857.webp)

### ③ Check the result for each device

WS, downstairs Amp Pro and bedroom Amp all show Unchanged in the example. Their current and saved addresses match. Recover is disabled when there is nothing to update. Tap Close.

![Three unchanged devices, with Recover disabled and Close available](../manual-assets/images/6859.webp)

### If a device shows Ready to update

Check the name and the old and new IP addresses in that row. If correct, check the box and tap Recover. The app updates the registration and related addresses, then reloads. It keeps the existing registration for devices it cannot find or for which it has no saved ID.

## After registration

Tap a newly added device icon to control it; long-press to see its control panel, including its IP address. Registration alone does not start playback or alter existing group connections. Already registered devices are not duplicated. If a device fails to respond, review the reason, select it again and tap “Retry connection checks”. Importing groups does not change playback or connections. Existing imported groups retain their names and colors; groups with unresolved members are skipped with an explanation.

## Connection safety

If the certificate of an already registered endpoint changes, it is not automatically trusted. Use “Review changed connection” to verify and approve the endpoint individually, then select it again and retry the connection check. Do not approve a device you cannot identify. A device name alone does not prove its identity.

[Previous: Installation](install.md) · [Back to contents](../manual-en.md) · [Next: Bulk registration & group import](bulk.md)
