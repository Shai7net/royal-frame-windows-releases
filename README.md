# Royal Frame for Windows — releases

Downloads for Royal Frame on Windows. **There is no source code in this repository**, and that is
deliberate rather than an omission.

## Why a second repository

The application checks for updates by reading this repository's releases. Reading a *private*
repository requires a token, and a token shipped inside an installed program is not a secret: anyone
who installs the software can read it out of the binary and gain access to whatever that token can
reach. Pointing the check at the private source repository would therefore hand every user read
access to the source.

The files here were always going to be given to every user, so there is nothing in this repository to
protect — and the application needs no credential at all to check for a new version.

The source lives in a private repository and stays there.

## Installing

Download `RoyalFrame.scr` and `RoyalFrame.exe` from the latest release, then run
`install-screensaver.ps1` from the same release. It asks for administrator rights once, because
Windows only lists screensavers that live in `System32`.

The installer puts the program in `C:\Program Files\Royal Frame`, records that location so the
screensaver can find its artwork, and copies the `.scr` where Windows will list it.

## A note on the SmartScreen warning

Until code signing is in place, Windows SmartScreen and some antivirus products will warn about these
files. An unsigned `.scr` is the file type they flag hardest. The warning is accurate — the files
are unsigned — and it will go away when a certificate is in place, not before.
