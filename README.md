# Worst Class | Android playtest 0.5.1

[Download Worst Class for Android](https://github.com/xenoaitham/worst-class-playtest/releases/download/v0.5.1-test/WorstClass.apk) · [Test release and checksum](https://github.com/xenoaitham/worst-class-playtest/releases/tag/v0.5.1-test)

Install this update over the previous APK on every phone. This is a sideloaded Android test for ARM devices. Voice chat is optional and starts off.

## Get future updates

Install this GitHub build once, even if you tried the earlier local 0.5.1 APK. Open the downloaded APK and tap **Update**. Keep your existing installation to retain your profile and friends.

Starting with this build, the home menu checks GitHub for newer playtests. Tap **Download update** to open the APK download in your browser, or **Later** to keep playing. You can also tap **Check for updates** on the home screen. Android asks you to approve installation.

## What to try

- Choose any empty chair, switch desks and reopen the drawer. Tap one of two models to hold it. Your remaining items follow you between desks.
- Eat the banana and throw the peel into the teacher’s path. Try pranks against classmates and the teacher.
- Look down in first person, try both teacher attacks, crawl between chairs and watch the practice teacher patrol. Check door frames and staff-room furniture for flicker.

## Turn on Android notifications

Open **Friends > Online** and tap **Notifications • Off**. Allow notifications in Android and wait for **On**. Each friend needs to do this on their own phone. Tap a notification to open the inbox. Accept or decline inside the game. Use the same switch to turn alerts off.

Notifications cover friend requests, invitations and requests to join. You can invite an offline friend. If you ask to join an offline friend, accepting the request creates a fresh room and invites you back. Closing the host game still ends the old room.

For testing, use a phone with Google Play services and an internet connection. Open the updated game once and enable alerts before closing it. Android Force stop, battery restrictions or disabled notifications can prevent delivery. A notification can become stale if a room closes or fills. Check the in-game inbox for current requests.

## Play across networks

1. Open **Friends** and choose **Online**. Tap **My friend code** to copy it. Send that code privately to your friend.
2. Your friend enters your code and taps **Add friend**. Accept the request in **Friends**. You can now see each other's status.
3. Choose **Host Room**, then **Create online room**. Tap **Invite friends** and choose **Invite**. Your friend can also choose **Ask to join** while you are hosting.
4. After approval, the guest checks the microphone setting and taps **Join room**. The host starts once all players appear. Keep the host phone in the game.

You can also use **Share** or **Copy link** in an online room. On Android, opening a recognized room link joins with the microphone off. If your chat app does not make the link clickable, paste it into **Join with code** or enter the eight-character code. Everyone should update to get free seating and banana traps. Mixed rooms with 0.4.0 use the previous seating and prank rules.

Friend codes identify a profile. Room codes let anyone with the code enter an unlocked room. Both have eight characters and go in different places. For a one-time game, use **Join with code**. The **Nearby** tab and six-character room codes still work on the same local network.

## Playtest limits and privacy

Friend requests last seven days. Room invitations and join requests last three minutes while the room remains available. Requests to offline hosts last ten minutes. Rooms lock at match start.

If you enable alerts, the service stores a Firebase device registration token. Google Firebase Cloud Messaging handles delivery. Alerts include the sender’s nickname and request type. The cloud service stores a nickname, friend code, device credential digest, friend relationships and requests. Only accepted online friends see your online status. Nearby discovery still broadcasts your nickname on your local network. Use a nickname you are comfortable sharing. The profile belongs to this installation. Clearing app data or uninstalling can lose access to your friend list. Remove a friend to end the connection for both players.

The app checks this repository for the playtest relay address. The game host runs the round. The development PC can stay off.
