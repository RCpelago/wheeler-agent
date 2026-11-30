# Wheeler Agent

Wheeler Agent is a small Windows app that goes with the Wheeler website. Hold the middle mouse button and your own pie wheel of shortcuts appears under your cursor. Move to a slice and let go to run it.

It is part of a student research project. **You don't need it to try Wheeler.** The Training pages and the practice sandbox on the website work in your browser, with nothing to install.

## Download

[**Download WheelerAgent.zip**](https://github.com/YOUR-USERNAME/wheeler-agent/releases/latest/download/WheelerAgent.zip) (always the latest version)

The zip holds two files: `Wheeler.Agent.exe` (about 190 MB once extracted) and a small `appsettings.json` with the website address. Right-click the zip, choose **Extract All**, and keep the folder somewhere you won't delete it.

## Check your download

Open PowerShell in the folder with the zip and run:

```
Get-FileHash .\WheelerAgent.zip -Algorithm SHA256
```

The result should be:

```
A6829C63B69BBD408446D2626866140F23F2EB1A4E20743E34FFA2C8EA344B7B
```

If it doesn't match, don't run the file. Delete it and tell us.

## What it does

- It runs on your own PC and talks to the Wheeler website through your browser, using an address (127.0.0.1) that only your PC can reach.
- Wheel usage counts (how often and for how long you use the wheel, and which shortcuts) can be shared with your Wheeler account for the research. This is on by default and you can switch it off.
- The website's **What Wheeler records about you** page lists everything that is recorded.

## Windows may show a warning

The app isn't code-signed yet, so Windows may show **Windows protected your PC**. If you downloaded it from this page and the SHA-256 above matches, choose **More info** and then **Run anyway**. If you're unsure, skip the Agent and use the website on its own.

## About

[Project name, school and contact email: fill this in]
