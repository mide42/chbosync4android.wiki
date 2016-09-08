As of [*version 1.3*](Changes-ChBoSync-Version-1.3) _ChBoSync_ does *NOT* notify the user when the authentication against the [[SyncML]] server (e.g. Horde) has failed due to a change of the password on the server. This means that it looks like changed data on the client was successfully sent to the server, but in reality this was not done. If you then log out with _ChBoSync_, the app is detecting a changed account and tries to rsync the data. This means that **you could lose unsynced changes** made on the mobile client.

<br/>

# Workaround

* Ensure that you have no unsynced changes on any device with _ChBoSync_ before changing the password on your [[SyncML]] server.

* Change the password on the server.
* Change the password on all your devices before changing any data relevant for _ChBoSync_ (i.e. calendar entries, contact, notes in [[OI-Notepad]] on these devices). 




