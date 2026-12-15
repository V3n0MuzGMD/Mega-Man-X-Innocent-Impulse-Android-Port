Mega Man X: Innocent Impulse (MMXII v0.3) – Android / Galaxy A16 5G (SM-A166M)


Android project ready to generate the APK. The game (Construct 2/HTML5, originally NW.js for Windows) runs inside a WebView, 100% offline, with no permissions required.


Generate the APK (choose ONE option)


A) GitHub Actions (no installation required) – ~5 min




Create a private repository on GitHub and upload this folder (use git; uploading through the browser may skip the hidden .github folder):

cd MMXII-Android
git init -b main && git add -A && git commit -m "MMXII Android"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main





Go to the Actions tab → "Build APK (MMXII - A166M)" → when it finishes, download the MMXII-A166M-apk artifact.




B) Android Studio


Open the MMXII-Android folder → wait for Sync → Build > Build APK(s) using the release variant
(or, in the terminal: ./build_apk.sh).


Output: app/build/outputs/apk/release/app-release.apk.


Requires JDK 17 and Android SDK (platform 34).


Install on the A166M


Copy the APK to your phone and open it (allow "install unknown apps" for your file manager),
or via USB: adb install MMXII-v0.3-A166M.apk.


The APK is signed with the app/mmxii-release.jks keystore (password mmxii2026): future updates will install over the existing version without losing saves. If distributing it, generate your own keystore.


Controls




Touch
In-game Key
Xbox Gamepad (default game mapping)




D-pad (8 directions)
Arrow Keys
D-pad / Left Analog Stick


JUMP
Z
A


SHOT
X
X


DASH
C
LB


SPEC
D
RB


GIGA
Space
B


ARMR
W
Y


◀ WPN / WPN ▶
A / S
LT / RT


PAUSE
Enter
Start






Android Back button = Pause (only during stages).


When using an Xbox controller, the on-screen buttons disappear; touching the screen brings them back.


⚙ (next to PAUSE): size, opacity, vibration and auto-hide.


Do not remap the KEYBOARD in the game menu (the touch buttons use the default mapping). The gamepad can be remapped freely.


Xbox controller: Bluetooth or USB-C cable (OTG).




Optimizations for the A166M




Immersive fullscreen, landscape orientation, notch handling, edge "back" gesture disabled over the controls.


Locks the screen at 60 Hz (the game itself recommends 60 Hz; the A166M also supports 90 Hz, which would speed up the game's logic).


Audio without "tap to activate", automatic pause when leaving the app, screen always on.




Structure




app/src/main/assets/www/ – the game + mmxii-shim.js (replaces NW.js, gamepad bridge, app exit) + mmxii-touch.js (touch controls).


app/src/main/java/.../MainActivity.java – WebView, internal asset server (with HTTP Range), gamepad, 60 Hz, notch.




