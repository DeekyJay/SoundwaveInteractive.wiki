# Welcome to the Soundwave Interactive wiki!

SoundwaveInteractive the a desktop application that allows streamers on [beam.pro](http://beam.pro/) to use an interactive soundboard.

## Features
* Static, Dynamic, & Individual Cooldown
* Sortable Sound Library
* Multiple Profiles
* Easy Setup
* Audio Output Selection
* Volume Management

## FAQ
**Were you previously Leviathan5 that created Beam Soundly Interactive?**  
Yup!

**Can I transfer over my previous soundboard interactive game on Beam over to the new app?**  
Currently, this is not possible. If this is a heavily requested feature, I may implement it.

**Is the soundboard available in other languages?**  
If enough interest is shown, it's possible to implement localization.

**What audio file formats are supported?**  
Standard audio files that web browser support such as mp3, wav, midi.

**How can I add buttons, remove buttons, or change the layout of the soundboard?**   
**_[Note: Do not make changes to the soundboard while modifying the Dev Lab game]_**  
If you would like to do any modifications to the soundboard, navigate to [https://beam.pro/lab](https://beam.pro/lab), click "Interactive Games", locate the Soundboard Interactive 
Soundboard game in the list, and click _Control Editor_. From there, here are your options:
 - **To add a button**, on the right side click _NEW_, this new sound will be at the bottom of this list.
   - Click and drag this button from the bottom of the list onto the grid. (Remember to do add them to each grid!)
 - **To remove a button**, find the button on the right side associated with the number on the grid and click the red trash bin to remove it.
 - **To resize buttons** on the grid, simply grab the handles on the edges of each button.
 - **To move buttons** on the grid around, simple grab and the drag the buttons.
**Finally**, once you have made all your changes, click save on the top right of the Dev Labs. Once you've done this. Click the _Load Changes from Beam_ button.
![Dev Lab Example](http://deek.io/soundwave/wikidata/devlab.png)

**In the Dev Lab, can the soundboard have multiple states?**  
No.

**In the Dev Lab, can I rename the game?**  
No, the game must stay as the default Soundwave Interactive Soundboard

**The soundboard does not seem to connect to Beam. What can I do?**  
This issue is usually because an anti-virus or firewall is blocking the application. Make an exception for this application.  
Attempt to run the application as an Administrator, or even right click and troubleshoot compatibility. The settings it recommends should help it.

## Connectivity Issues
Sometimes Windows might not allow the connection going in or going out of Soundwave Interactive.  
Some of the messages you might see on the application are as followed:
- "It appears we're having troubles contacting home."
	- This occurs when the application can not contact our API to authenticate.
- "Failed to Connect to Beam"
	- This occurs when the application fails to contact Beam’s API
- "Uh oh! We’re struggling to shake hands with Beam!"
	- This occurs when the application fails to connect to Beam’s Interactive servers.

### Solution
These issues have only been reported happening on Windows and the majority of the people were able to fix this issue via adding it to the Windows Firewall as a trusted application.

**As a general rule**, please add the following as trusted applications in your firewall:
 - "C:\Users\<PC username>\AppData\Local\Soundwave Interactive\Soundwave Interactive.exe"
 - "C:\Users\<PC username>\AppData\Local\Soundwave Interactive\app-<version>\Soundwave Interactive.exe"
#### Windows 10 Windows Firewall Guide
**Step 1)** Search for "Allow an app through Windows Firewall" in the start menu  
![Search For Firewall](http://soundwave.deek.io/wikidata/searchforallow.gif)  
**Step 2)** Once inside the firewall application, click "Change Settings", click "Allow Another App..", then click "Browse" on the new window.   
![Inside Firewall](http://soundwave.deek.io/wikidata/insideallow.gif)  
**Step 3)** Navigate to your user’s AppData folder. Inside the Local folder, there is a "Soundwave Interactive" folder. Inside that folder, there may be various "app-<version>" folders. Go inside the latest version and add the "Soundwave Interactive.exe". Make sure both Public and Private checkboxes next to it are checked on.  
![Navigate](http://soundwave.deek.io/wikidata/navigate.gif)  
**Step 4)** Click "OK", **RESTART** the application, and test it out!  