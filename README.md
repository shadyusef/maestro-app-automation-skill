# maestro-app-automation: a Claude skill

Helps Claude take an Android app from nothing to a full [Maestro](https://maestro.mobile.dev) UI regression suite, one
module at a time, with an HTML report and bug files with evidence.

**The process:** Explore, Plan, Approve, Build, Run. Claude asks before it builds and asks again before it runs any test.

## How it works
![How the skill works: Claude asks about the app, explores it by hand and agrees the bugs and module order with you. For each module it plans, waits for your approval, builds, waits for your approval to run, then reports. It finishes with end-to-end, smoke and regression suites.](docs/how-it-works.png)

## What you get
- A project layout with all test data, locators and settings in JSON files
- Scripts to build the data, run a suite and create the HTML report (included inside the skill file)
- One bug file per bug, linked to the tests that fail because of it
- Smoke, regression and end-to-end suites
- Fixes for Maestro problems met along the way

## Requirements
- Windows with PowerShell, Maestro CLI, Java, adb and Node.js
- An Android phone or emulator with your app installed
- Claude with access to that computer

## Install
**Claude app**
1. Download this repository and zip the `maestro-app-automation` folder.
2. In Claude, open **Plugins**, click **Add**, choose **Upload plugin**, and pick the ZIP. If your sidebar shows
   **Customize** instead, use **Customize > Skills > + > Create skill > Upload a skill**.

**Claude Code:** copy the `maestro-app-automation` folder to `~/.claude/skills/`.

## Use
Start a new chat and write something like:

> Use maestro-app-automation for my app.

Claude first asks for the app, device, project folder, report title and any spec.

## Example
[General Store App - Automation testing](https://github.com/shadyusef/General-Store-App-Automation-testing) is the
project this process comes from: 40 tests and 9 documented bugs.

## Limits
Tried on one project, on Windows with Maestro 2.10.0 and one Samsung phone. It has not been used on a second real app
yet. iOS, Mac and Linux were not tried.
