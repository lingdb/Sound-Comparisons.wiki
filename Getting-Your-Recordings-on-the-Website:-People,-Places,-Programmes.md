If you are a field worker and want to contribute your language data to the Soundcomparisons Website, this Wiki page wants to be useful for you.

In order for a recording to appear on the Soundcomparisons Website, it needs to go through a process of three steps:

1) Fieldworkers clean up and pre-edit the sound file so that it is mostly silent (cut off background noise) and that only the words that are supposed to go to the website are left in this master soundfile. This does **not** imply cutting one recording into individual sound files. The Editors do that with the script we have.)

2) Editors tag the words to go to the website with the Phonetic Toolbox "Praat".

3) Editors extract from one long sound file the amount of individual sound files (three per word - in .mp3, .wav and .ogg) & uploading those individual sound files to the server, which is fed by our database. (done by Editors)

The chain fieldworker - editor - database needs to work as smoothly as possible to avoid extra hours of hard, but tedious work. Please have a look at the three groups "people", "places" and "programmes" in order to get an idea of how to proceed, where to get passwords, etc.


***

# PEOPLE

## Fieldworkers
- determine the word list they want to apply
- do recordings
- pre-edit and clean up those recordings
- share the pre-edited recordings on _Owncloud_ with the _editors_.

## Transcribers
- transcribe the pre-edited and cleaned up soundfiles into

 a) a textgrid, provided by the Editor or

 b) transcription tables created by Paul Heggarty, or

 c) into their own Excel (!) sheets ( -> please note that the whole infrastructure is based on Windows programming). 

Fieldworkers may also adopt the Role of a transcriber, obviously.

## Editors
- make sure the sound quality is preserved
- tag recordings in _PRAAT_and extract the individual sound files that go to the server
- upload those sound files to the server
- report their progress & stay in contact with the fieldworkers on Github

## "Databaser"
- provides sheets for the "Nested Structure", transcriptions, index files and Reference Sheets


***


# PLACES

## Owncloud - The MPI's Cloudservice
- get access via your Institute's e-mail address
- get access to the SndComp folders of your study with Paul Heggarty
- save your spreadsheets, transcriptions, recordings and textgrids here.
- A typical study folder system looks like this:

1. To Clean Up [for Fieldworkers - upload your pre-edited sound files here)
2. To Mark Up in Praat [for Editors - save your cleaned up sound files here)
3. To Transcribe [for Editors - save your cleaned up sound files and Praat-textgrids here)
4. Transcriptions [For Fieldworkers/Editors: save your transcriptions here]
z Language References [for Fieldworkers and "Databasers": save "Nested Structure" and Reference Sheet here]

This is a default order - folder names and functionalities may be changed and added according to each team's needs.

## Github
- bugs and inprovements to the website are reported here
- Fieldworkers, Editors and "Databasers" discuss issues about naming, uploading, and other inconsistencies here.
- Get yourself an account on www.github.com and ask Paul Heggarty to add you to the SoundComparisons repository.

## Server
- provides the coding and the sound for the website
- upload all your extracted individual sound files here!
- access via IT team in Jena (needs VPN connection to the Institute's network)

***

# PROGRAMMES

We are using those audio-processing and file storing programmes:

* **Audacity**: Sound processing freeware (dhttp://audacityteam.org/, version 2.0.5 or newer) + library add-in LAME (download at http://lame.sourceforge.net/download.php, 3.98.3 or newer)

* **Praat**: Phonetic toolbox (http://www.fon.hum.uva.nl/praat/, version 5.4.15 or newer).

* **ffmpeg**: library and programs producing application, one copy on your local disk.

* **Owncloud**: an optional desktop version of this cloud service (https://owncloud.com/).

