## 1. Supported operating system

This document will describe installing the SEMA 4.0 firmware on Windows-based operating systems. The supported and tested Linux OSs are listed below.

- Windows 10, 11

## 2. Installing SEMA on Windows

### 2.1. Installing essential packages

Before installing the installer, ensure the Microsoft Visual C++ 2015-2022 Redistributable (x64) package is installed.

Download link: https://aka.ms/vs/17/release/vc_redist.x64.exe

### 2.1 Download the SEMA for Windows

Download the SEMA Installer package for Windows from the link below.

Link: https://github.com/ADLINK/sema-windows/tags

After downloading, unzip the file. It contains,

- Installer folder 

- SEMA EAPI & Sample Code folder

- Readme.txt file

### 2.3 Installing SEMA through the installer

Double-click on the “**ADLINK_SEMA_Package_installer.msi**” to start the installation.

Click the “Next” button on the Setup Wizard.
<p align="center">
<img src="SEMA Installation Guide for Windows.assets/Picture1.png" display="block" margin-left="auto" margin-right="auto"/>
</p>


Mention the Installation path and click “Next.”
<p align="center">
<img src="SEMA Installation Guide for Windows.assets/Picture2.png" display="block" margin-left="auto" margin-right="auto"/>
</p>


Click “Install” to install the files to the mentioned installation path. 
<p align="center">
<img src="SEMA Installation Guide for Windows.assets/Picture3.png" display="block" margin-left="auto" margin-right="auto"/>
</p>


Click the “Finish” to exit the Setup Wizard.
<p align="center">
<img src="SEMA Installation Guide for Windows.assets/Picture4.png" display="block" margin-left="auto" margin-right="auto"/>
</p>


Upon successful installation of the SEMA installer, the device manager shows "SEMA Device" under System Devices without any yellow bang.

### 2.4 Installation path

The installed files will be saved in the following path: “C:\Program Files\Adlink\SEMA”.