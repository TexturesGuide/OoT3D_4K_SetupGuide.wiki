## How to set up a 4K HUD Single-Screen Experience for OoT3D using OBS (Open-Broadcaster Software)

I've received lots of requests from people for a way to display the HUD (rupees, hearts, items etc.) on the top display. Unfortunately, this is not possible in a simple and clean way currently (There are **no mods available yet** for displaying the HUD on the top screen of the game only, like the Project Restoration HD HUD mod for Majora's Mask 3D but for OoT3D). However, using some third party software (OBS) it's possible to achieve a similar effect as the HD HUD mod for Majora's Mask 3D in OoT3D by doing some clever trickeries with chroma keying and masking. I have achieved precisely such an effect, with all the necessary preset settings you need to achieve it available right here for you to use yourself!

**Using this method and my 4K textures, you can experience a truly immersive single-screen OoT3D experience with beautiful visuals!**

<img width="3840" height="2160" alt="Screenshot 2025-10-27 10-35-44" src="https://github.com/user-attachments/assets/a9788e93-5947-4ce8-827b-c668ccf0d555" />

<img width="3840" height="2160" alt="Screenshot 2025-10-27 10-36-35" src="https://github.com/user-attachments/assets/571c309f-3e4c-443b-aaa0-7e3f322c4a72" />

<img width="3840" height="2160" alt="Screenshot 2025-10-27 10-37-37" src="https://github.com/user-attachments/assets/ae7803ae-0068-436e-86c4-fa8777b7e2cc" />

<img width="3840" height="2160" alt="Screenshot 2025-10-27 10-37-26" src="https://github.com/user-attachments/assets/a19cba4c-2cff-4fc7-a0c8-3262244a04a4" />


## How does this work?
In short, this method uses chroma-keying (color masking) in third party software, OBS (Open Broadcasting Software), to mask out and overlay various UI elements from the bottom screen of the game to the top one. Basically copy-pasting the UI from the bottom screen to the top screen, which means you can play the game with only the top screen in fullscreen with no need to switch to the bottom screen as frequently (you still need to access it for some menus and item swaps, but it's not strictly necessary and the bottom screen can still be navigated using only a controller at any time). This setup means your game will be running in fullscreen in the background, while OBS captures the game's display output in the background and renders it in its own window, where the masked out UI elements get overlaid on top of. You can then set the OBS window to fullscreen, and use that as your primary game window for actually playing the game. There is no noticeable input lag with this method, however it is a bit more resource intensive than playing the game on it's own, so keep that in mind before you decide to try this method.

**So let's get started!**
But first, there are some **pre-requisites** for this method you need to be aware of, and it *is* a bit glitchy, so please don't expect perfect results!

**================================================**
**This is what you need:**
**================================================**

* **Windows is ideal for this setup**, but this should work on Linux / Mac as well (no guarantees however, I haven't tried it on those platforms). It will not work on Android.
* A **relatively modern graphics card** that is able to run a display at 4K or higher (it does not need to be able to run the game in 4K, only the display)
* A display that can display in 16:9 widescreen.
> _The display does not need to be able to output in 3840x2160 (4K) at 60 FPS natively, but your operating system (Windows) MUST be set to at least 1440p for this method to work._
> _If you have an ADM or NVIDIA graphics card, then setting the resolution higher than your monitor supports in your graphics card control panel will work with this setup, and should produce great looking results. Basically, you need to force Windows to display the operating system in 4K for this method to work._
* **OBS** (download it from the OBS website: https://obsproject.com/)
* You need my special **4K UI Overlay Custom Textures** for the user interface in 4K (download them further down), which have been modified to work best for this method in particular. It uses a strong magenta / pink color in some parts of the menus which allows for easier and cleaner masking using chroma-keying in OBS, which this method relies on. **Don't freak out if some of the menus look magenta, that's normal when using this method.**
* The **OBS Scene Collection** I have created, which is provided alongside the custom textures. Again, this preset assumes that your monitor or TV is currently set to 4K and will not work unless that is the case.

================================================
Follow these steps:
================================================

1. Make sure that you have the texture pack installed and working Citra normally.
1b. Copy and paste the included "user" folder into your texture pack folder (in the same place as the existing "user" folder is located). Select "overwrite" when it asks.

2.
In Citra, IF you are using the 4K version of the UI patch ONLY:
> set the "View" > "Screen Layout" to "Side by side". << VERY IMPORTANT!

2.
In Citra, IF you are using the 1440p version of the UI patch ONLY:
> set the "View" > "Screen Layout" to "Large Screen". << VERY IMPORTANT!

2. In Citra, IF you are using the 4K version of the UI patch ONLY:
3. Next, in your graphics card control panel (for Nvidia GPUs this is the Nvidia Control Panel), set your resolution on your monitor to 4K. You may have to create a custom resolution for this that is 3840x2160 if it doesn't exist already.
4. In the Windows display settings, set your resolution to 3840x2160 or 2560x1440, on your display.
5. Next, open OBS and import the included scene collection that came with these instructions through the top hotbar in OBS.
6. A scene called "OOT3D4K_User_Interface_x.x" should be imported, alongside a couple of window sources.
7. Next, open up OOT in Citra. Make it fullscreen.
8. In OBS, if it's not automatic, open all the "sources" inside of the scene and select the window source window to be the game window (Citra).
9. In OBS > Settings > Video, set both resolutions to 3840x2160 (or 2560x1440, if that's your resolution) and the frame rate to 60 or 30 (both will work).
10. Configure your inputs in Citra to work.
11. In OBS, right click the video preview in the middle of the screen and select "Fullscreen projection" > The screen you want to play on (this can be the same screen you're using for the game, it doesn't matter).

That's it! You should now have a user interface visible on-screen in game. If you have any questions, please ask on Discord.

Useful Information:

* The UI is a WIP, and has several issues. They are all visual bugs though, and nothing game breaking, as this method modifies or adds no code to the game or emulator.
* The touch screen will display as pink outside of OBS, this is normal because the way this method works is by "keying" out the pink color from the bottom screen and only leaving the icons and text to be projected onto OBS.
* Naturally, it will work on all regions and language versions of the game.
* You can use "J" on your keyboard to hide / unhide the extra UI elements. This is particularly useful in cutscenes, where some of the UI elements may display incorrectly and distrupt the experience.
* Since the installation is external, uninstalling is simple. Just don't start OBS and set the game view back to how you want it.


Made with love, enjoy! :D
-Henriko