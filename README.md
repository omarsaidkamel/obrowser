# OBrower — Tabbed Windows Forms Browser

A C# desktop exercise that embeds the Windows Forms `WebBrowser` control and adds basic tab/navigation controls.

## Features

- Create and close tabs.
- Navigate to an address entered in the address field.
- Back, forward, refresh and stop handlers.
- Update the tab title when a document finishes loading.

## Run on Windows

1. Open [OBrower.sln](OBrower.sln) in Visual Studio with C# desktop support.
2. The project targets **.NET Framework 4.0 Client Profile**. Supply compatible targeting support or retarget a separate working copy.
3. Build and start the project with `F5`.

## Example walkthrough

1. Create a new tab before using the navigation controls.
2. Enter an address in the address field and use the navigation button.
3. Try refresh and then close the tab.

The new-tab handler navigates to Google automatically. For controlled experiments, change that initial URL in [Form1.cs](OBrower/Form1.cs) to a local test page.

## Scope and compatibility

This is a legacy embedded-browser exercise. The `WebBrowser` control uses an older Windows browser engine, so modern sites and authentication flows may not work as expected. It is suitable for studying form events and navigation, not as a general-purpose secure browser. No app screenshots are checked in.
