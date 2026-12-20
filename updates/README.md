# Version numbers for the phone apps

Each file holds only the number of the latest version of one app, for example `{"version":"1.0.2"}`.
The apps read it at most once a day to say "New version". Each app's release job writes its file after the APK
is released, so a phone is never told about a file it cannot download.
Nothing else goes here: no links, no names, no personal data.
