# Privacy policy, permissions, technical notes and disclaimer

Flex4WiiM 1.2.93 · 2026-11-29

## Privacy policy

Flex4WiiM sends no data to servers operated by the developer. Device registrations, Smart Control rules and control history are kept on your Android device. There is no developer account, advertising SDK or third-party usage analytics SDK.

Local data includes WiiM names, IP addresses, device identifiers, certificate fingerprints, group names and members, scenes, presets, alarms, saved stream URLs, selected pictures and display preferences. Track titles, artists and playback state reported by WiiM are used for display and routing controls. Widget display data is cached locally.

Smart Control uses Android notification access after you grant access and enable the feature. On your device, it checks new notifications from the apps selected in your rules. A matching token in the title, body or expanded text triggers the corresponding action. Notification bodies are not logged. The app stores your rules, the last selected sending app, the most recent execution result and information used to identify the last selected or playing device. Recent matched notification identifiers are held briefly in memory to prevent repeated actions. Flex4WiiM does not record your voice. If you use a voice assistant, its provider handles your speech and routines.

Network destinations include your WiiM and the media servers you select on your local network. Stream and artwork providers may receive the connecting IP address. Opening a search passes the search terms, such as title and artist, to the music app or website you select.

Weather is optional. A location search sends the place name you enter to Open-Meteo. A forecast request sends the coordinates of the place you selected manually. The app does not use GPS. If you supply an API key, the app stores it locally and sends it to Open-Meteo with location searches and forecasts. Settings backups exclude the key. With AI chat integration enabled, tapping the chat button copies the prompt and track details specified by your template to the clipboard and opens your chosen HTTPS address. A blank template leaves the clipboard unchanged. You choose whether to paste and send the message. Each external service has its own privacy policy.

Backup and deletion. A voluntary settings export is an unencrypted JSON file. Depending on your selection, it can contain device names, IP addresses, tokens embedded in URLs, pictures and scenes. Smart Control notification rules and widget display caches are excluded from the normal settings backup. Individual rules can be deleted in the app. Clearing app data in Android or uninstalling removes app-local data. Delete any exported files separately.

Diagnostics and contact. Monitoring history and crash diagnostics are kept locally. If you copy diagnostics, screenshots or a backup for support, you choose whether to share them. Check for names, private addresses and URL tokens first. Contact Wiimer on the WiiM Community Forum with questions or to request deletion of feedback you shared. Posts are also subject to the forum’s policies.

## Android permissions

Notification access is special access. Android grants notification listeners broad access. Flex4WiiM checks the sending app against enabled rules before matching notification text. You can disable Smart Control in the app and revoke Flex4WiiM’s notification access in Android settings.

Posting notifications (Android 13 and later) allows monitoring, playback and timer services to display their own notifications. Android manages this permission separately from access to other apps’ notifications.

Network, Wi-Fi state and multicast support local discovery, device control and access to selected media, artwork and weather services.

Reading audio files is used for My Music. Android 13 and later use the music and audio permission. Android 12 and earlier use legacy storage read access. You can select custom images through the Android system picker.

Foreground services, connected-device services and wake locks support user-initiated monitoring, widget actions, local streaming and timers. Exact alarms and boot events support scheduling and restoring alarms after a restart. Android power restrictions may delay background work. The app does not request microphone, camera, contact or location permissions.

## Technical notes

Discovery reads device identifiers and group information before registration. On registration, the app stores the certificate fingerprint you confirmed and checks it on subsequent HTTPS control connections to that WiiM. Verify the device and address on first use. UPnP/DLNA discovery and browsing and certain local playback connections use unencrypted HTTP.

With Home Music Share, media normally travels directly from your media server to WiiM. For My Music, Android temporarily serves the selected music over local HTTP, restricting access by the receiving WiiM’s IP address and a randomized path. Keep both devices on the same trusted network during playback.

Meters and the analyzer can open an additional audio connection for supported sources. Readings are estimates derived from available data. The app does not capture all WiiM output or audio from other Android apps. A visual meter effect alone does not establish the speaker’s output level.

Group presets are sent to the playback leader. With Current device, a single playing room is the target. With Last active device, if all rooms are stopped, a new media request goes to the more recently selected room or room where playback last started. If several rooms are playing and the rule cannot identify an eligible target, it skips the action. Notification delivery and background execution depend on Android and the sending service.

A scene alarm can run a saved Multi-Preset on its assigned device or group, or an Action on the targets saved in its steps. Both use their saved settings and volume. Temporary alarm volume and automatic stopping do not apply to either type. If the saved item changes, open the alarm editor, review it and save again. Alarms restored from a backup are disabled.

## Disclaimer

Flex4WiiM is an independent controller developed by Wiimer. It is not an official application of WiiM, Linkplay, Spotify, Amazon, Google or Apple. Names, trademarks and displayed artwork belong to their respective rights holders.

Available controls and results depend on WiiM hardware and firmware, Android, WebView and the network. Alarm timing, volume fades and continued availability of third-party services cannot be guaranteed. Scenes and group switches can change real device inputs and volume. Check the target at low volume on first use.

These terms apply to the extent permitted by applicable law. They do not limit liability for intent or gross negligence, any liability that cannot legally be excluded, or your statutory rights.
