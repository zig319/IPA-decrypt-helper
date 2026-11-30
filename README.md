IPA Decrypt Helper - a small desktop front-end for londek/ipadecrypt.

  * Search the App Store by name (Apple's public iTunes Search API).
  * Decrypt the selected app with ipadecrypt and save the .ipa to your Downloads folder.
  * Optionally copy the .ipa to your jailbroken iPhone over SFTP (and optionally install it).

Requirements on the PC: Python 3.9+ (with tkinter, included in the python.org installer),
ipadecrypt.exe already set up with `ipadecrypt bootstrap`. The phone transfer needs
the `paramiko` package; the app offers to install it for you the first time.

Only use this on apps you are entitled to decrypt, and do not redistribute the results.

You can download ipa decrypt [here](https://github.com/londek/ipadecrypt/releases).
