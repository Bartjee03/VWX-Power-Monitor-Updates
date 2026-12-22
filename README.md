# Power Monitor updates

Power Monitor is a plug-in for Vectorworks 2026 and 2027, on Windows and Mac. It shows the power (W) and current (A) of the lighting devices in your drawing.

You probably came here from **Update now** in the plug-in: a new version is available.

## Download the update

1. Sign in to the [customer portal](https://portal.bartjee.nl/powermonitor/).
2. Download the zip for your Vectorworks version and your system (Windows or Mac).

The latest version number is in [latest.json](latest.json). The plug-in itself is not in this repository.

## Install the update

1. Close Vectorworks.
2. Unzip the download. You get a folder named `PowerMonitor`.
3. Put that folder in the `Plug-ins` folder of your Vectorworks user folder and replace the old `PowerMonitor` folder. You can find the location of your user folder in the Vectorworks preferences, on the *User Folders* tab.
4. Start Vectorworks.

To check your version, open **Power Monitor Settings** and go to **About**.

## What this repository is for

Power Monitor reads `latest.json` to see if there is a newer version. It only reads the version number. It never downloads or installs anything by itself.
