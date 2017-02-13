# Introduction

[Download](https://oc.gnz.mpg.de/owncloud/remote.php/webdav/SndComp/All%20-%20Scripts%20for%20Praat/auto-create-tiers-and-speech-segments.praat)

This Praat script, `auto-create-tiers-and-speech-segments.praat`, performs the following functions:

**Detect and segment speech**
- Create the default Sound Comparisons TextGrid.
- Automatically detect silences and (what is presumably) speech in elicitation recordings.
- Allow the user to configure speech/silence detection parameters and add additional left and right margins to those that are auto-detected.
- Debug mode to better see what the auto-detect settings are doing and adjust them and the margins accordingly.
- Automatically create segments for speech and label them as such.
- Allow the user to review and manually change the automatic segmentation results, or to start over using new parameters.

**Insert glosses**
- Open Sound Comparisons index files and automatically insert the glosses they contain into the segments identified as containing speech. (Currently supports Malakula and Brazilian languages).
- Allow the user to modify the automatic gloss insertion results by changing whether a given segment is treated as speech or silence.

**Finalize processing**
- Remove debugging and auto-detection tiers, if present.
- Prompt the user to save the newly-created TextGrid file.

If you're feeling exceedingly lucky, you can choose to run all three options at once and hope everything falls into place. However, greatest flexibility and best results will be had by running each of the three functions separately and doing manual adjustments after the first two.

# Installation

We're going to assume that you have Praat installed in `C:\Praat` (Windows) or `~/Praat` (Linux). If not, it's probably a good idea to do so. We're going to call both of these `[Praat Directory]`.

Download the `auto-create-tiers-and-speech-segments.praat` file from [here](https://oc.gnz.mpg.de/owncloud/remote.php/webdav/SndComp/All%20-%20Scripts%20for%20Praat/auto-create-tiers-and-speech-segments.praat) and save it in `[Praat Directory]`. From this directory, you can manually open and run the script through Praat, but this is clumsy and inefficient, so we're going to add a pair of dynamic buttons to the Praat object window.

1. In the **Object** window, open the script in Praat: `Praat` | `Open Praat script...`.
2. In the **Script** window, select `File` | `Add to dynamic menu...`.
3. In the **Add to dynamic menu** window, type `Sound` in the *Class 1* field, `1` in the *Number 1:* field, and `SndCmp: AutoCreate` in the *Command:* field. Leave all other fields with their default values. Click on `OK` one the window looks as follows: 
![Praat dynamic menu creation window 1](https://github.com/lingdb/Sound-Comparisons/blob/master/site/img/extern/Screenshot--Praat--Add-to-dynamic-menu.png)
4. Now repeat steps 1. and 2.
5. In the **Add to dynamic menu** window, type `TextGrid` in the *Class 1* field, `1` in the *Number 1:* field, and `SndCmp: AutoCreate` in the *Command:* field. Leave all other fields with their default values and click on `OK`.

Now, when you select either a **Sound** or **TextGrid** object in the Object Window, you'll have a new button called `SndCmp: AutoCreate` in the dynamic menu on the right, as seen in this screenshot:
![Praat dynamic menu](https://github.com/lingdb/Sound-Comparisons/blob/master/site/img/extern/Screenshot--Praat--Dynamic-menu.png)

# Usage: Detect and segment speech


# Usage: Insert glosses


# Usage: Finalize processing