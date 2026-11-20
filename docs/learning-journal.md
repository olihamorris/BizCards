# Learning Journal - BizCards (CSE 310 Mobile App Module)

## 07 November 2026 - Session 1: Environment setup and first run

**What I worked on**
- Checked that Android Studio and the Android SDK were installed and up to date.
- Created an Android emulator (Medium Phone, API 30) and tried to run it.
- Created a new project called BizCards using the Empty Activity (Jetpack Compose) template with Kotlin.
- Fixed Gradle sync problems and ran the default app on my own phone (HMD Nokia 1.4).
- Created a docs folder for this learning journal and my time log.

**What I learned**
- A new Android project needs the internet the first time, because Gradle downloads many libraries.
- The emulator can be very slow on my laptop. Running the app on a real phone over USB is a good alternative.
- To run on a real phone, USB debugging must be allowed on the phone, and the phone then shows up in the device box in Android Studio.
- "Project Files" view shows the real folders on disk, while "Android" view shows a simplified version.

**Problems and how I solved them**
- The emulator stayed on a black screen and then a boot screen for a long time. I stopped it and used my own phone instead.
- The Gradle sync failed with "Unknown host dl.google.com". The cause was no internet connection, after a power cut stopped the download. I turned the internet back on, clicked Try Again, and the sync finished.
- The first build also failed with the same host error. After the internet was working again, I ran it again and it succeeded.

**Result**
- The default app built successfully and opened on my phone showing "Hello Android!".

**Next steps**
- Create the time log and set up the GitHub repository.
- Learn Jetpack Compose basics (composables, state, layouts) and start the Deck List screen.

**GitHub setup**
- Created a public GitHub repository called BizCards.
- In Android Studio's terminal I ran git init, git add ., git commit, then connected the repository and pushed with git push -u origin main.
- I made a typing mistake in the journal file name (.mg instead of .md). I will rename it and push the fix.

**Time today**
- Two working blocks: 10:05 to 12:07 and 14:17 to 16:00 (about 3 hrs 45 mins), including waiting for the emulator and the Gradle downloads.

## 07-08 November 2026 - Session 2: Deck List screen

**What I worked on**
- Replaced the default MainActivity.kt with my first real screen, the Deck List screen.
- Created a FlashCard data class holding a term and a definition.
- Built the screen in Jetpack Compose with a title, two text fields (Term and Definition), an "Add card" button, and a scrollable list of cards.
- Tried to run it on my phone, but the phone had stopped appearing in Android Studio.

**What I learned**
- A data class is a simple Kotlin class for holding information, such as a flashcard.
- mutableStateListOf and mutableStateOf let Compose update the screen automatically when the data changes.
- LazyColumn shows a scrollable list, and each item can be drawn as a Card.
- Imports matter: Modifier must be imported from androidx.compose.ui, and a wrong import shows red text in the code.

**Problems and how I solved them**
- The Modifier word showed red because the import was wrong. I changed it to import androidx.compose.ui.Modifier.
- My phone no longer appeared as a device. I checked that File transfer was selected for USB, then used "Revoke USB debugging authorizations" in Developer options, turned USB debugging off and on, and reconnected the cable. The phone then appeared in the Device Manager.
- I opened the TalkBack developer settings by mistake. Developer options on this phone is under Settings > System > Advanced.

**Next steps**
- Run the Deck List screen on my phone and confirm it works.
- Commit and push the code to GitHub.
- Add a second screen and navigation between screens.

## 08 November 2026 - Session 3: Study screen and navigation

**What I worked on**
- Ran the Deck List screen on my phone and tested adding a card.
- Added the Navigation library so the app can move between screens.
- Built the Study screen, where a card flips between its term and definition when tapped.
- Added the "I knew it" and "Review again" buttons, a score, and a Finished screen with a "Study again" button.
- Tested every button on my phone, then committed and pushed the code to GitHub.

**What I learned**
- Navigation in Compose uses a NavController and a NavHost. The NavHost lists the screens, and navigate() moves to one.
- State can be shared between two screens by keeping the list of cards in one place (the parent function) and passing it to both screens.
- remember and mutableStateOf keep values such as the current card number, the score and whether the card is flipped. When a value changes, the screen updates itself.
- A new library is added in the dependencies block of the app's build.gradle.kts file, and then the project must be synced with the internet on.

**Problems and how I solved them**
- Red errors appeared for NavHost and composable ("unresolved reference"). The Navigation line was missing from the dependencies block, because I had typed the material3 line twice by mistake. I replaced the extra line with the Navigation dependency and synced again, and the errors disappeared.
- A top-level build.gradle.kts and an app-level build.gradle.kts both exist. The dependencies must go in the one inside the app folder.

**Result**
- Both screens work on my phone. Cards can be added, studied, flipped and scored, and the Back button returns to the card list.

**Next steps**
- Add a Room database so that cards are still there after the app is closed.
- Write the README and record the demo video.
- Submit the module.

## 09 November 2026 - Sessions 4 and 5: Room database

**What I worked on**
- Added the Room database so that flashcards are saved on the phone and stay after the app is closed.
- Added the KSP plugin and the Room libraries to the project's build files and synced the project.
- Created a new file, CardDatabase.kt, with the card table (FlashCard), the DAO (the actions on the table) and the database itself.
- Changed MainActivity.kt so that the screens read their cards from the database and save new cards into it.
- Tested on my phone: I added cards, closed the app completely, opened it again, and the cards were still there.

**What I learned**
- Room saves data in a small database on the phone itself, so it stays when the app is closed or the phone restarts. The data stays on that phone only.
- Three parts make up a Room database: an Entity (the table), a DAO (the actions such as get all cards and insert), and the Database class.
- KSP is a tool that reads labels like @Entity and @Dao and writes the long database code for me.
- A Flow gives the screen the latest list of cards, and the screen updates by itself when a card is saved.
- Database work runs in the background (a coroutine) so that the screen does not freeze.
- A file's package line must match its folder, and duplicated lines can cause red errors.

**Problems and how I solved them**
- After a power cut the project dropped off the recent projects list. I opened it again with Open, chose the BizCards folder and let it import.
- CardDatabase.kt showed red errors because the package line was written twice. I deleted the extra line and the errors disappeared.
- The first build failed with "No such host is known (dl.google.com)" because Room's code generator needed a download. I turned the internet on, ran again, and it succeeded.
- I worked around power cuts by saving often and committing to Git in small steps.

**Result**
- Cards I add (for example Revenue and Coins) are still there after I close and reopen the app.

**Next steps**
- Commit and push the Room version to GitHub.
- Add useful comments to all the code and test everything one more time.
- Write the README, record the demo video, finish the time log and submit.

## 12-14 November 2026 - Preparing the demo and code walkthrough video

**What I worked on**
- Planned the structure of the video: introduction, app demo, code walkthrough, and what I learned.
- Went through each part of the code and learned to explain it in my own words: the FlashCard table, the DAO, the database, navigation, the Deck List screen and the Study screen.
- Worked out how to record the app on my phone with OBS and how to join several short clips into one video.
- Ran the app again as a final check before recording.

**What I learned**
- The video should show the app running first, then walk through the code.
- Recording in short clips protects my work from power cuts, and the clips can be joined later.
- In OBS, a window capture, the webcam and the microphone give a recording with my face, the screen and my voice.
- Explaining code means saying what each part is for in simple words, not reading it line by line.

**Problems and how I solved them**
- OBS reported that it had not shut down properly after a power cut. I chose Run Normally and checked that my sources were still there.
- Builds take a long time on my laptop. I plan to build once as a final check, then record the demo without rebuilding.

**Next steps**
- Add or check useful comments in all the code files.
- Record the demo and code clips, then join them into one video.
- Write the README, finish the time log and submit.



## 14 November 2026 - Adding comments and rehearsing the code

**What I worked on**
- Rehearsed explaining each part of the code on my own, in my own words.
- Added a description comment at the top of MainActivity.kt and CardDatabase.kt, explaining what each file does and what its main parts are.

**What I learned**
- Good comments explain what a part is for, not each line of code.
- A short description at the top of a file helps anyone who opens it for the first time.
- Saying the code out loud before recording shows me which parts I do not understand yet.

**Next steps**
- Practise recording the app on my phone with OBS.
- Record the demo and code clips, then join them into one video.
- Write the README, finish the time log and submit.

## 14 November 2026 - Preparing to record the phone demo with OBS and scrcpy

**What I worked on**
- Planned how to record my Android app running on my Nokia 1.4 with OBS Studio.
- Found out that scrcpy is the tool that mirrors the phone screen onto the laptop.
- Downloaded the Windows 64-bit release of scrcpy from the official Genymobile page on GitHub and extracted the ZIP file.
- Connected the phone to the laptop with a USB cable.
- Read about Developer options and USB debugging, which the laptop needs before it can talk to the phone.

**What I learned**
- scrcpy shows the phone screen in a window on the laptop, and OBS can record that window.
- Software releases on GitHub come as ZIP files, and I must pick the right one for Windows 64-bit.
- USB debugging must be on, and the laptop must be authorised on the phone, before mirroring can work.

**Problems**
- It took some time to find the right download on GitHub.
- The USB cable was connected, but the scrcpy connection was not yet working when I stopped.

**Next steps**
- Turn on USB debugging, allow the laptop, start scrcpy and check that the phone screen appears on the laptop.
- Set up OBS to capture the scrcpy window, with my webcam and microphone.
- Record a short test, then record the demo clips.

## 15 November 2026 - Connecting my phone to the laptop for the OBS demo

**What I worked on**
- Tried to connect my Nokia 1.4 to the laptop with scrcpy so that OBS can record the app.
- Opened a terminal inside the scrcpy folder and ran the command adb devices to see whether the laptop could see the phone.
- Checked the USB mode on the phone and set it to File transfer.
- Turned Developer options and USB debugging back on.

**What I learned**
- adb devices lists the phones the laptop can control. An empty list means the laptop cannot see the phone.
- The same USB cable can do only one job at a time, either File transfer or USB tethering (sharing the phone's internet), so I cannot use both together.
- adb, scrcpy and OBS all work without the internet, over the USB cable alone.
- Developer options can hide itself again, and tapping Build number seven times brings it back.
- Windows SmartScreen shows a warning when it cannot go online to check a file.

**Problems and how I solved them**
- The device list was empty because Developer options and USB debugging were switched off. I unlocked Developer options again and switched USB debugging on.
- I confused the TalkBack accessibility settings with Developer options. The correct place is under Settings, System.

**Next steps**
- Unplug and replug the cable, tap Allow on the USB debugging box, and check that adb devices shows my phone.
- Start scrcpy, then set up OBS to capture the scrcpy window with my webcam and microphone.
- Record a test, then record the demo and code clips.  

## 16 November 2026 - Choosing how to record the demo video

**What I worked on**
- Looked into Loom as a recording tool. Its free plan limits videos to 5 minutes and 25 recordings, and the phone app could not record my screen and face together.
- Decided on a plan: record my face with the phone's Camera app, record the app demo with the phone's screen recorder, record the code walkthrough with OBS Studio on the laptop, and join the clips in Clipchamp.
- Learned how to make the pause button appear in OBS (Settings, Output, Recording Quality set to High Quality, Medium File Size).
- Wrote a demo script of about 75 seconds: add a card, study with flip and score, finish, go back, then close and reopen the app to show that the cards are saved.
- Practised explaining the code with flashcards.

**What I learned**
- Free tools have limits, so I should check them before I depend on a tool.
- One finished video can be made from several clips, as long as it shows the demo, the code walkthrough and my face.
- A short script keeps a demo clear and on time.

**Problems and how I solved them**
- OBS had no visible pause button and the laptop camera angle was wrong, so I chose to use my phone for my face and for the demo recording.

**Next steps**
- Test the phone's screen recorder for 10 seconds, then record the face clips and the demo.
- Record the code walkthrough with OBS, join the clips, write the README, finish the time log and submit.

## 16 November 2026 - Troubleshooting the OBS Studio camera display

**What I worked on**
- Spent 15 minutes, from 11:52 am, troubleshooting the webcam display in OBS Studio.
- The camera image appeared upside down, and the viewing angle made it look as though the camera was positioned underneath my chin.
- In OBS Studio I opened the camera source's Transform settings and changed the rotation from 180 degrees back to 0 degrees. I also used the Reset Transform option to restore the camera's default position.
- I compared the OBS display with the Windows Camera application to find out whether the problem came from the laptop's webcam or from OBS Studio.

**What I learned**
- The Windows Camera application displayed my image correctly, which showed that the problem was specific to OBS Studio.
- Transform settings in OBS change how the picture is shown, so a rotation that was right one day can be wrong when the camera behaves differently.
- Comparing the same camera in two programs helps me find where a problem begins.

**Result**
- The troubleshooting identified the source of the display problem, but further adjustments were still needed to correct the camera angle.

**Next steps**
- Check the OBS preview and correct the camera angle, or use my phone's camera for the clips with my face.
- Record the demo and code clips, join them, write the README, finish the time log and submit.

## 19 November 2026 - Recording and editing the demo video

**What I worked on**
- Recorded the app demo and the code walkthrough, recorded clips with my face, and joined them into one video.
- Uploaded the video to YouTube.
- Spent about 2 hours 37 minutes on recording, editing and fixing a problem.

**What I learned**
- Recording in short clips makes it easier to repeat one part without starting again.
- Joining clips is simple once each clip has a clear purpose.

**Problems and how I solved them**
- The app stopped building because of a stray extra character, a W, at the end of a closing bracket. I searched for it, deleted it and the build succeeded again.

**Next steps**
- Write the README and add the video link.
- Finish the time log, push everything to GitHub and submit.