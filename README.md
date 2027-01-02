# Worst Class | Android playtest 0.6.6

[Download the Android APK](https://github.com/xenoaitham/worst-class-playtest/releases/download/v0.6.6-test/WorstClass.apk) · [Release and checksum](https://github.com/xenoaitham/worst-class-playtest/releases/tag/v0.6.6-test)

Install this APK over your existing app. Tap **Update** and keep your profile and friends. Everyone in a room needs the same game version.

## Hall passes

The two restroom entrances are now next to each other across from the classroom. Students can open an empty stall without a pass. Tap the stall button, press J or use controller Y. Only approved visits earn phone points.

When offered, tap Raise Hand. Teachers can approve the request or let it expire. On an approved trip, students earn two points per ten seconds of phone use, up to six. Teachers can follow and check a stall. Watch for the yellow splash and slippery floor.

## In-game updates

This release requires the full APK. For future compatible patches, choose **Download update** in the game. The download can resume after an interruption. The game verifies the signed patch before restarting. If the first launch fails before reaching the lobby, reopen the game to return to the previous version. Android or engine changes will still require an APK.

## Voice chat

Enable **Voice chat** when hosting. Grant microphone permission, then tap **Microphone** to speak. If you previously muted playback, open **Menu** and tap **Unmute**.

Students can whisper to the nearest classmate they face within 2.2 m. A teacher within 2.2 m can overhear a whisper from any direction. Walls block sound. Teachers can speak to students up to 19 m away. Test with headphones, first close together and then farther apart.

Please report your phone model, Android version, host or guest role and what each person heard. Physical phone testing is still needed.

## Turn on Android notifications

Open **Friends > Online** and tap **Notifications • Off**. Allow notifications in Android and wait for **On**. Each friend needs to do this on their own phone. Tap a notification to open the inbox. Accept or decline inside the game. Use the same switch to turn alerts off.

Notifications cover friend requests, invitations and requests to join. You can invite an offline friend. If you ask to join an offline friend, accepting the request creates a fresh room and invites you back. Closing the host game still ends the old room.

For testing, use a phone with Google Play services and an internet connection. Open the updated game once and enable alerts before closing it. Android Force stop, battery restrictions or disabled notifications can prevent delivery. A notification can become stale if a room closes or fills. Check the in-game inbox for current requests.

## Play across networks

1. Open **Friends** and choose **Online**. Tap **My friend code** to copy it. Send that code privately to your friend.
2. Your friend enters your code and taps **Add friend**. Accept the request in **Friends**. You can now see each other's status.
3. Choose **Host Room**, then **Create online room**. Tap **Invite friends** and choose **Invite**. Your friend can also choose **Ask to join** while you are hosting.
4. After approval, the guest checks the microphone setting and taps **Join room**. The host starts once all players appear. Keep the host phone in the game.

You can also use **Share** or **Copy link** in an online room. On Android, opening a recognized room link joins with the microphone off. If your chat app does not make the link clickable, paste it into **Join with code** or enter the eight-character code.

Friend codes identify a profile. Room codes let anyone with the code enter an unlocked room. Both have eight characters and go in different places. For a one-time game, use **Join with code**. The **Nearby** tab and six-character room codes still work on the same local network.

## Playtest limits and privacy

Friend requests last seven days. Room invitations and join requests last three minutes while the room remains available. Requests to offline hosts last ten minutes. Rooms lock at match start.

If you enable alerts, the service stores a Firebase device registration token. Google Firebase Cloud Messaging handles delivery. Alerts include the sender’s nickname and request type. The cloud service stores a nickname, friend code, device credential digest, friend relationships and requests. Only accepted online friends see your online status. Nearby discovery still broadcasts your nickname on your local network. Use a nickname you are comfortable sharing. The profile belongs to this installation. Clearing app data or uninstalling can lose access to your friend list. Remove a friend to end the connection for both players.

The app checks this repository for the playtest relay address. The game host runs the round. The development PC can stay off.
