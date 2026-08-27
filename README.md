# MAS Auto Launcher

A small Windows batch launcher for running Microsoft Activation Scripts (MAS) in unattended mode.

## What it does

The script:

* checks for administrator privileges;
* requests elevation through UAC when necessary;
* downloads MAS from its official endpoint;
* launches MAS using the unattended mode switch.

## Usage

Download `launch.bat` and run it.

Windows will request administrator privileges through UAC.

## Disclaimer

This project is only a small launcher/wrapper around Microsoft Activation Scripts.

It is not the MAS project and does not claim ownership of MAS.

Microsoft Activation Scripts:

https://github.com/massgravel/Microsoft-Activation-Scripts

Review the script before running it and use it at your own risk.

## License

The launcher code in this repository is provided under the MIT License.

Microsoft Activation Scripts is a separate project and is distributed under its own license.
