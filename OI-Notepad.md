_"OI Notepad"_ is an open source app for managing personal notes on Android devices (_"OI"_ stands for _"Open Intents"_). You have to install this app on your Android device to be able to synchronize notes with _ChBoSync_.

The developers of _ChBoSync_ are _NOT_ related to the developers of _"OI Notepad"_.

_"OI Notepad"_ can be installed from Google's app store at https://play.google.com/store/apps/details?id=org.openintents.notepad . The APK file of this app is also available for direct download at https://code.google.com/p/openintents/downloads/list .

For more information about _"OI Notepad"_ see:
  * http://caique.arvixe.com/~oi/notepad

  * http://code.google.com/p/openintents/

<br>

The app can also be obtained via [_F-Droid_](https://f-droid.org), which is an alternative app store that offers only open source apps:<br>

  * Webpage with appstore entry for _OI-Notepad_: https://f-droid.org/repository/browse/?fdid=org.openintents.notepad
    (download link for APK file at bottom of page)
    
  *  Webpage with appstore entry on https://fossdroid.com, which is an alternative web frontend for F-Droid:   
     https://fossdroid.com/a/oi-notepad.html

_F-Droid_ has its own app store client app for the installation of apps, but you can also download the installation files (APK files) using the web frontend.
     
<br>

The data exchange between _ChBoSync_ and _OI Notepad_ is realized using a so called [_Content Provider_](http://developer.android.com/guide/topics/providers/content-providers.html). 


## Syncing notes with a Horde server

When using a [_Horde Groupware Server_](Horde) the you can have several notebooks. 
If there is more than just one notebook, then _ChBoSync_ seems to sync only the _first_ notebook, whereas _"first"_ means the first notebook according to the alphabetical order (i.e. the notebook that is the upper-most one in the list of notebooks on the left side of the WebUI).
<br>

## Encrypted notes

_OI Notepad_ can encrypt individual notes if the companion app  [_OI Safe_](https://play.google.com/store/apps/details?id=org.openintents.safe) is also installed on the device. 
However, syncing of encrypted notes is not supported by _ChBoSync_ so far.