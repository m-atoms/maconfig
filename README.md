# maconfig

A keyboard-first Mac setup for people who like Windows-style snapping, window switching, and quitting an app when its last window closes. Use this page to look up a shortcut, set up a new Mac, or record what you learn.

## Shortcut reference

⌘ Command · ⌥ Option · ⌃ Control · ⇧ Shift

| I want to… | Press | What handles it |
| --- | --- | --- |
| Open the launcher | ⌥ Space | Raycast |
| Type a ChatGPT prompt from any app | ⌘ J | ChatGPT floating controls |
| Open clipboard history | ⌥ V | Raycast |
| Capture a region and save it to `~/Pictures/Screenshots` | ⌥ ⇧ S | Shottr |
| Switch apps | ⌘ Tab | macOS |
| Cycle through open windows of the current app | ⌘ + grave accent (the key above Tab on a US keyboard) | macOS |
| Snap left / right | ⌃ ← / → | Raycast |
| Maximize / restore the previous size | ⌃ ↑ / ↓ | Raycast |
| Enter or leave full screen on its own desktop | ⌃ ⌘ F | macOS, in supported apps |
| Toggle Dock auto-hide | ⌥ ⌘ D | macOS |
| Close a tab or window / quit the whole app | ⌘ W / ⌘ Q | Active app |
| Minimize this window / hide the whole app | ⌘ M / ⌘ H | macOS |

### Editing text

Keep Command + Arrow available for writing. Adding Shift to any movement below selects the text you cross.

| Distance | Keys |
| --- | --- |
| One character | ← / → |
| One word | ⌥ ← / → |
| Start / end of line (Windows Home / End) | ⌘ ← / → |
| Start / end of document (Windows Ctrl + Home / End) | ⌘ ↑ / ↓ |

Option + Delete removes the preceding word. Fn + Delete deletes forward. The modifier convention in this setup is Command for app commands, Option for tools and word movement, and Control + Arrow for arranging windows. In Terminal, Control + C interrupts a running command and Command + C copies selected text. [Apple keyboard reference](https://support.apple.com/en-us/102650)

### Why use Control for snapping?

Control + Arrow gives each window action a two-key shortcut. Disable the four conflicting Mission Control shortcuts (Mission Control, Application windows, Move left a space, Move right a space). Command + Arrow remains available for document navigation and Option + Arrow for moving through text. To keep the native Control + Arrow bindings, use Control + Option + Arrow for snapping instead.

## Set up a Mac

1. **Reclaim the bottom edge.** In System Settings → Desktop & Dock, enable **Automatically hide and show the Dock** and disable **Tiled windows have margins**. Use maximize for everyday work. Full screen moves the app to its own Space.
2. **Give ChatGPT its own shortcut.** Switch to **Codex** in the app’s mode picker, open Settings (⌘,), choose **Keyboard shortcuts**, search for **Mini**, and assign **⌘J** to **Show Mini**. The installed 26.1120 build uses this label for its global shortcut. Some documentation calls the command “Show pet.” If the row is missing even in Codex, see the [keybindings workaround](https://github.com/openai/codex/issues/48756). This opens the floating prompt and focuses the text field. Keep ChatGPT running. The global binding can take precedence over Finder’s Show View Options and Codex’s Toggle bottom panel. [ChatGPT floating controls](https://learn.chatgpt.com/docs/pets)
3. **Set up Raycast.** Assign **⌥Space** to the launcher. Under Settings → Extensions, assign **⌥V** to Clipboard History. Under Window Management, bind the four arrows from the table to Left Half, Right Half, Maximize, and Restore. [Window management](https://manual.raycast.com/window-management) · [Clipboard history](https://manual.raycast.com/clipboard-history)
4. **Switch between windows.** Use **Command + Tab** to choose the app, then **Command + grave accent** to cycle through its visible windows. Click a minimized window in the Dock to restore it.
5. **Quit when the last window closes (optional).** Install the Swift Quit fork with the ⌘H fix, grant it Accessibility access, and enable automatic startup. Choose **All Apps Except The Following** and add Bitwarden to the exceptions list. [Swift Quit fork builds](https://github.com/m-atoms/swiftquit/actions/workflows/build.yml)
6. **Save region screenshots.** In Shottr, bind area capture to **⌥⇧S**, enable saving after capture, and choose `~/Pictures/Screenshots`. [Shottr](https://shottr.cc/)

### Check the setup

Open two PDFs in separate Preview windows. Snap one left, maximize it, then restore its previous size. Cycle between the two PDFs with Command + grave accent. Close one PDF and keep reading the other. Close the last PDF and check that Preview quits.

From Finder, press ⌘J and type into the ChatGPT prompt. Dismiss it, open Raycast with ⌥Space, copy a fresh word, and look for it with ⌥V. Capture a region with ⌥⇧S and check the destination folder.

## Field notes

**2026-12-09 · Hiding ChatGPT.** Pressing ⌘H could make Swift Quit interpret an empty Accessibility window list as a closed window. The fork reads the app’s own hidden state through Accessibility and checks it again immediately before sending a quit. On macOS 26, a test app stayed running while hidden with zero windows and quit after its last restored window closed. The packaged build also passed a live test using Preview’s ⌘H menu command. [Build and test log](https://github.com/m-atoms/swiftquit/actions/runs/48444904548). To check the installed build, open a ChatGPT window, press ⌘H, wait past the quit delay (two seconds by default), then use ⌘Tab to return to the same window.

**2026-11-30 · Configuration check.** Dock auto-hide is enabled and tiled margins are off. ChatGPT’s Mini binding is saved as ⌘J. Raycast shows ⌥Space for the launcher and ⌥V for Clipboard History. Raycast Window Management is enabled with all four Control + Arrow bindings above. The four conflicting macOS shortcuts are disabled. Physical-key testing is still pending. The upstream Swift Quit 1.5 build was initially installed. Accessibility and automatic startup are enabled. The saved mode covers all eligible apps except Bitwarden. Preview stayed running after its last PDF closed in two tests on macOS 26.5.1. The [personal Swift Quit fork](https://github.com/m-atoms/swiftquit) handles Preview’s Open picker and temporary Accessibility read failures. Its macOS 26 tests open a real PDF, minimize it, restore it, close it, and verify that Preview exits. See the [test runs](https://github.com/m-atoms/swiftquit/actions/workflows/build.yml) and [security review](https://github.com/m-atoms/swiftquit/blob/main/SECURITY-REVIEW.md). Installing the upstream Homebrew cask gives you upstream behavior. The fork was subsequently installed and verified on this Mac. After replacing the signed upstream app, removing its old Accessibility entry and adding the installed fork enabled it. Closing the last test PDF with the red button quit Preview while Swift Quit remained running.

**GMMK external keyboard.** A login agent runs a device-specific navigation remap when the matching board connects. It corrects the Home, Page Up, Page Down, End, and Delete keys to match their keycaps. The board also has a macOS modifier override swapping left and right Alt/Option with their respective Windows/Command keys. Control stays Control, so the same snap shortcuts apply on both keyboards.

**2026-11-29 · macOS 26.5.1.** The initial inspection confirmed Shottr’s area-capture binding, auto-save setting, and screenshot folder. Dock auto-hide was off and tiling margins were already off. Raycast’s clipboard binding and the rest of the proposed setup still needed hands-on verification.

**When a global shortcut stops working:** Open the utility and run the action from its menu or launcher. If the action works there, check the shortcut assignment and competing bindings. If simply opening the utility restores the shortcut, check Launch at Login and the Swift Quit exclusions.

**Keeping this useful:** When a shortcut changes, update its row and setup step together. Add a dated field note for discoveries worth remembering: what happened, what fixed it, and how you checked it. Include the macOS or app version when behavior depends on it.
