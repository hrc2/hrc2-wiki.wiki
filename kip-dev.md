# Kip - Software Dev Guide

<img src="http://milab.idc.ac.il/wp-content/uploads/2017/03/kip-4.jpg" width="250">

## Pre-requirements:

- You need to have a [Bitbucket](https://bitbucket.org) account and be approved to Read the relevant repositories

## Getting the RMS Workspace
1. Download and Install [Android Studio](https://developer.android.com/studio/index.html)
1. Clone the [RMS](https://bitbucket.org/BennyMegidish/rms/src) and [RMS Android Extension](https://bitbucket.org/milab/rms-android-extension/src) Bitbucket Repos to a common directory

## Building the KipVitra Example
1. In Android Studio, open a new project form Version Control
1. For URL give `https://[YOUR-USERNAME-HERE]@bitbucket.org/kipteam/kipvitra` 
1. Open the `settings.gradle` file in a text editor and set the `rms` and `androidext` paths to point to where you set up the RMS libraries above.
1. Refresh Gradle Sync to build your project. 
   1. Address any errors that come up by clicking on the suggested link.

## Troubleshooting
- If you are getting a "missing platform" or "Failed to find target" error, make sure you have the necessary Android SDK installed. In Android Studio go to `Preferences > Appearance and Behavior > System Settings > Android SDK`. At time of writing, this was version 24.