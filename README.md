# OOFSponder ReadMe

OOFSponder sets your Microsoft 365 Out of Office (OOF) messages from your working hours and saved messages.

![Image of primary UI](/ReadMeImages/PrimaryOOF.png)

## Getting Started

Install the signed, CDN-based version from [OOFSponder CDN Install](https://aka.ms/OOFSponderInstall).

OOFSponder uses a self-updating launcher instead of ClickOnce.
Existing ClickOnce installations receive a migration prompt.
Migration can require approval and installation prompts.
The new installation continues to update automatically.

1. Set your working hours for each day.
2. Select **Off Work** for days you do not work.
3. Compose your **Internal** and **External** OOF messages.
4. Select **Save Settings**.

If a day's start and end times match, OOFSponder does not schedule an OOF message for that day.

You can compose a message in Outlook and paste it into OOFSponder to keep its formatting.
**Save Settings** stores your settings locally and sends your OOF settings to Exchange Online immediately.
OOFSponder checks your schedule every 10 minutes.

Closing the window leaves OOFSponder running in the background.
Double-click its system tray icon to open the window again.
To close the app completely, right-click its system tray icon and select **Exit**.

## New in 4.2 — Insider
 
- **Theme selection (Preview):** Choose **Light**, **Dark**, or **System**.
- **New OOF message editor (Preview):** Try the RoosterJS HTML editor for accessibility and theme support.
- **Initial sync and recovery:** Improved behavior when the app first syncs and recovers.

Both preview features are optional.
Theme selection is off by default.

### Choose a theme

1. Open **File > Theme (Preview)**.
2. Select **Enable theme selection (Preview)**.
3. Select **Light**, **Dark**, or **System** from the same menu.
4. Exit OOFSponder through its system tray menu.
5. Start OOFSponder again.
6. ### Light and Dark with the new editor

Both images show the Rooster editor with sample messages.

| Light | Dark |
|---|---|
| <img src="/ReadMeImages/Rooster-Light.png" alt="Rooster editor in Light theme" width="360"> | <img src="/ReadMeImages/Rooster-Dark.png" alt="Rooster editor in Dark theme" width="360"> |

### Try the new OOF message editor

1. Select **File > Enable new OOF message editor (Preview)**.
2. Exit OOFSponder through its system tray menu.
3. Start OOFSponder again.

The new editor uses RoosterJS and Microsoft Edge WebView2. Moving to the new editor finishes up full theming and preps for the localization work coming in early CY27.

To return to the old editor, clear **File > Enable new OOF message editor (Preview)**.
Exit OOFSponder through its system tray menu.
Start OOFSponder again.

## Alternate Messages

Use **Alternate OOF** for an unexpected absence, an extra day away, or a company holiday.

1. Select **Alternate OOF**.
2. Set your alternate Internal and External messages.
3. Adjust your working hours or **Off Work** days for the absence.
4. Select **Save Settings**.

OOFSponder returns to your Primary OOF messages after working hours start on your next scheduled workday.

![Image of secondary UI](/ReadMeImages/AlternateOOF.png)

## Extended OOF

Use Extended OOF for a longer absence, such as a vacation.

1. Select **Alternate OOF**.
2. Set your alternate Internal and External messages.
3. Select the day **before** your normal OOF schedule must resume.
4. Select **Enable Extended OOF**.

Extended OOF starts when you select **Enable Extended OOF**.
It can also cover an early departure.
For an absence that ends today, use **Alternate Messages** instead.

OOFSponder returns to your Primary OOF messages and normal schedule after the selected date.
It waits until your configured working hours start before it restores your Primary OOF messages.

![Image of secondary UI Selecting Date](/ReadMeImages/ExtendedOOF-1.png)

![Image of secondary UI Enabling Extended OOF](/ReadMeImages/ExtendedOOF-2.png)

## Audience Scope

**Audience Scope** controls who receives your External OOF message.

- **None:** Do not send an External OOF message. This option disables the External Message editor.
- **Contacts Only:** Send the External OOF message only to senders in your contacts.
- **All:** Send the External OOF message to all external senders.

![Image of the Audience Scope Drop Down](/ReadMeImages/AudienceScopeDropDown.png)

## Managing Saved Messages

OOFSponder automatically saves copies of your OOF messages when you edit them.
By default, it keeps 10 copies of each message type:

- Primary External
- Primary Internal
- Alternate External
- Alternate Internal

Open **File > Open Saved OOF Message...** to use a saved message.

![Image of Selecting the Open Saved OOF Messages Menu Item](/ReadMeImages/OpenSavedOOFMessages.png)

Open **File > Max Message History (x)...** to change the limit.
The number in parentheses shows the current limit.
Valid values range from 1 to 99.
When you save a lower limit, OOFSponder immediately attempts to remove older copies above that limit.

![Image of Selecting the Max Message History Menu Item](/ReadMeImages/MaxMessageHistoryMenuItem.png)

![Image of the Max Message History Dialogue Box](/ReadMeImages/MaxMessagHistoryDialogue.png)

## Report a Bug or Request a Feature

Use [GitHub Issues](https://github.com/EvanBasalik/OOFSponder/issues).
For preview problems, include your app version, update ring, theme, and whether the new editor is enabled.

Use the [localization bug template](.github/ISSUE_TEMPLATE/localization_bug.md) for problems with translated text, regional formats, or layout.
The template applies the `bug` and `localization` labels.

## Legacy ClickOnce Installer

The [legacy ClickOnce installer](https://evanbasalik.github.io/OOFSponder/production/OOFScheduling.application) remains available for older installations.
For a new installation, use [OOFSponder CDN Install](https://aka.ms/OOFSponderInstall).
