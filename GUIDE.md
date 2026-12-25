# RINGFALL guide

A 3D fighting game for Android in the style of the early arcade 3D fighters: punch, kick and guard, a square ring you can fall out of, best of three rounds. Four original fighters, practice against the computer, online matches through your own server, ranking, match history and replays.

Nothing here needs the internet.

## What is in the package

| File | Use it for |
|---|---|
| `ringfall.apk` | The finished game, ready to install on phones (Android 6 or newer) |
| `ringfall-server-ubuntu2204.tar.gz` | The server, with Node.js 22, PostgreSQL 14 and everything they depend on |
| `ringfall-android-project.zip` | The full Java source, with Gradle and all build tools |
| `ringfall-buildkit-ubuntu2204.tar.gz` | Optional: a Java compiler for Ubuntu, if you want to rebuild the game there |

## 1. Install the server (Ubuntu 22.04, Intel/AMD)

Copy `ringfall-server-ubuntu2204.tar.gz` to the server, for example on a USB stick, and run:

```bash
tar xzf ringfall-server-ubuntu2204.tar.gz
cd ringfall-server
sudo bash install.sh
```

At the end it prints two things: the address of the install page for phones, and the server address for the game. The server starts again by itself after a reboot.

Give the server a fixed address in your router (DHCP reservation), so that it does not change.

If the server uses a firewall other than `ufw`, open TCP 7600, UDP 7600 and TCP 8080. The installer opens them in `ufw` by itself.

## 2. Install the game on the phones

1. Connect the phone to the same network as the server. The Wi-Fi does not need internet. If Android asks whether to stay connected without internet, choose yes.
2. Open the install page in the phone's browser, for example `http://192.168.0.10:8080/`, and download the game. You can also copy `ringfall.apk` to the phone by USB cable.
3. Open the file. Android asks once for permission to install apps from this source.

## 3. Play

- **PRACTICE** works without any server. "Stands still" gives you a training partner that recovers its health.
- **ONLINE** finds the server by itself. Tap *New account* the first time. Then choose a fighter and tap *Quick match*, or challenge someone from the player list.
- **HISTORY** in the lobby shows your fights. *Watch* plays the replay.

### Controls

| Button | Action |
|---|---|
| Stick | Walk, crouch (down), jump (up). Tap toward or away twice to dash |
| P, K, G | Punch, kick, guard |
| THROW | P+G together. Grabs an opponent who is guarding |
| DODGE | K+G together. Steps into the background, or toward you while holding down |

Player 1 is always on the left and player 2 on the right. The sides swap in a rematch.

- Guard standing against high and mid attacks, and crouching (down + G) against low ones.
- To escape a throw, press P+G just as you are grabbed. If the throw used a direction, press that one too.
- When you are down, tap a direction to roll away, or press K to attack while getting up.
- The complete move lists are in the game under **MOVES**.

Bluetooth controllers also work.

## 4. Change the game

### With Android Studio

1. Unpack `ringfall-android-project.zip`.
2. In Android Studio choose *Open* and select the `android` folder. Trust the project.
3. Open the Gradle panel and run **ringfall > buildApk**. The result is `build/ringfall.apk`.

Android Studio itself cannot be included in this package. Bring its installer on a USB stick from any computer that can download it. On first start it offers to download the Android SDK: cancel that, this project does not use it.

The project is a plain Java project for Gradle, on purpose: Google's own Android build plugin has to be downloaded. The consequences are that the green *Run* button does not install to a phone, there is no emulator, and there is no layout editor (the game draws its own screens). Install the APK as in step 2 instead.

### Without Android Studio

Any computer with a Java JDK, version 11 to 21, can build the game:

```bash
cd android
java tools/BuildApk.java
```

On Ubuntu 22.04 the build kit provides the JDK:

```bash
tar xzf ringfall-buildkit-ubuntu2204.tar.gz
sudo bash ringfall-buildkit/install.sh
```

### Where things are

Everything is under `android/app/src/main/java/local/ringfall/`.

| Folder | Contents |
|---|---|
| `sim/Roster.java` | **Fighters and all moves**, as readable tables: speed, damage, reach, commands |
| `sim/Sim.java` | Fight rules: ring size, health, round time, guard, throws, juggles |
| `sim/Bot.java` | Computer opponent |
| `render/Body.java` | The look of the fighters: shapes, clothes, colours |
| `render/Anim.java` | Poses for every attack and reaction |
| `render/Stage.java` | The three stages |
| `ui/` | Menus, on-screen controls, health bars, sounds |
| `net/` | Server connection and online play |
| `app/` | The only Android-specific code: window, touch, sound, Wi-Fi |

**One rule:** when you change anything in `sim/`, raise `VERSION` in `Sim.java`. Then install the new game on every phone. Phones with different versions cannot fight each other, and replays from an older version can no longer be watched.

After a change, `gradlew testFight` checks that every move can still be performed and shows how balanced the fighters are.

### Give phones the new version

```bash
sudo cp build/ringfall.apk /opt/ringfall/app/public/ringfall.apk
```

Phones then download it from the same install page. It installs over the old one and keeps the settings.

Updates must be signed with the same key, `tools/ringfall.p12`. Its password is in `tools/signing.properties`. Keep a copy. If you ever hand the game to people outside your group, create your own key first.

### If you change the app name, the icon or the manifest

That step needs the small program `aapt`, which the Ubuntu build kit contains. Changes to Java code never need it.

## 5. Look after the server

| Task | Command |
|---|---|
| Is it running? | `systemctl status ringfall` |
| Read the log | `journalctl -u ringfall -f` |
| Restart | `sudo systemctl restart ringfall` |
| Settings (name, ports) | `sudo nano /etc/ringfall.env`, then restart |
| Back up the database | `cd /tmp && sudo -u postgres pg_dump -Fc ringfall > ringfall.dump` |
| Restore a backup | `sudo systemctl stop ringfall && cd /tmp && sudo -u postgres pg_restore --clean --if-exists -d ringfall < ringfall.dump && sudo systemctl start ringfall` |
| Update | Run `install.sh` from the new package. Accounts and matches stay |
| Remove | `sudo bash uninstall.sh` (add `--delete-data` to erase accounts too) |

A forgotten password cannot be recovered. This frees the name by deleting the account with its matches:

```bash
cd /tmp && sudo -u postgres psql ringfall -c "DELETE FROM players WHERE lower(name) = lower('NAME')"
```

## 6. How online play works

Each phone runs the whole fight. Only button presses travel over the network, through the server, 60 times per second by UDP. When a press arrives late, the phone rewinds a few frames and corrects the fight. At the end both phones report the result and a fingerprint of the fight. The server counts the match only if both agree. It also stores the presses, about 120 bytes per second, and that is the replay.

Accounts, lobby and results use TCP on the same port. Ratings are Elo, starting at 1000.

**Security:** this is built for a network you trust. The password itself is never sent and the server stores only a salted hash. But the connection is not encrypted, so someone recording the Wi-Fi could log in as you. Use a password you use nowhere else, and do not open the server to the internet.

## 7. If something does not work

| Problem | Try this |
|---|---|
| "No server answered" | Type the address by hand, for example `192.168.0.10`. Many guest networks block devices from seeing each other: turn off "client isolation" or "AP isolation" in the router |
| The install page does not open | Write `http://` in front and `:8080` behind the address. Check `systemctl status ringfall` |
| "App not installed" | An older copy signed with another key is installed. Remove it first |
| Fights stutter | Look at the ms number under the timer. Below 60 is good. Use 5 GHz Wi-Fi and connect the server by cable |
| The match ends when I switch apps | Intended: leaving the game gives up an online match |
| The game closes on start | With a USB cable and `adb`: `adb logcat -s RINGFALL AndroidRuntime` shows the reason |
