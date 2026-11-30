# Modern Run Dialog UI

**English** · [Tiếng Việt](README-vi.md) · [Русский](README-ru.md)

Modern Run Dialog UI replaces the Windows **Run** dialog (**Win + R**) and **Run new task** in Task Manager with a customizable launcher for apps, files, and commands.

This version is based on the [original mod source by caotu2005](https://github.com/caotu2005/windhawk-mods/blob/modernrunui/mods/modern-run-dialog-ui.wh.cpp).

## Layouts and themes

<table align="center" width="100%">
  <tbody>
    <tr>
      <td valign="middle"><strong>Classic</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/classic-history.png"><img src="Assets/Previews/classic-history.png" width="432" alt="Classic · Windows 11 Blur"></a><br>Windows 11 Blur</td>
      <td align="center" valign="middle"><a href="Assets/Previews/classic-idle.png"><img src="Assets/Previews/classic-idle.png" width="367" alt="Classic · Warm Paper"></a><br>Warm Paper<br><br><a href="Assets/Previews/classic-elevation.png"><img src="Assets/Previews/classic-elevation.png" width="497" alt="Classic · Dracula Velvet"></a><br>Dracula Velvet</td>
    </tr>
    <tr>
      <td valign="middle"><strong>Compact Mini-Pill</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/pill-history.png"><img src="Assets/Previews/pill-history.png" width="298" alt="Compact Mini-Pill · Fluent Solid"></a><br>Fluent Solid</td>
      <td align="center" valign="middle"><a href="Assets/Previews/pill-idle.png"><img src="Assets/Previews/pill-idle.png" width="259" alt="Compact Mini-Pill · Liquid Glass"></a><br>Liquid Glass<br><br><a href="Assets/Previews/pill-minimal.png"><img src="Assets/Previews/pill-minimal.png" width="220" alt="Compact Mini-Pill · Emerald Slate"></a><br>Emerald Slate</td>
    </tr>
    <tr>
      <td valign="middle"><strong>Fluent</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/fluent-history.png"><img src="Assets/Previews/fluent-history.png" width="414" alt="Fluent · Catppuccin Mocha"></a><br>Catppuccin Mocha</td>
      <td align="center" valign="middle"><a href="Assets/Previews/fluent-idle.png"><img src="Assets/Previews/fluent-idle.png" width="306" alt="Fluent · Windows 11 Mica"></a><br>Windows 11 Mica<br><br><a href="Assets/Previews/fluent-elevation.png"><img src="Assets/Previews/fluent-elevation.png" width="360" alt="Fluent · Nord Frost"></a><br>Nord Frost</td>
    </tr>
  </tbody>
</table>

## Features

- **Custom commands and suggestions.** Search for apps and Windows tools by typing their names. Add short names for your own commands, programs, and files. A custom command can request administrator privileges.
- **Command history.** Keep up to 50 recent commands, pin entries, and remove them individually.
- **Calculator and web search.** Enter an expression such as `sqrt(144)` or `2^10` and select the result to insert it and copy it to the clipboard. Type `google:<query>` to search in your default browser.
- **Run as administrator.** Launch a single command with administrator privileges or set elevation as the default. The mod honors the elevation option in Task Manager.

## Settings

<p align="center"><img src="Assets/Previews/settings.png" alt="Modern Run Settings open to Personalization"></p>

Shared options are available in both Modern Run Settings and Windhawk. In-app settings apply to the current user. Changing an option in Windhawk replaces the in-app choice for that option.

### Personalization

- Choose a built-in theme, follow the Windows color mode or pick light or dark, and use the **Windows (Fluent)** icons.
- Adjust the background color, opacity, and corner radii for panels and highlighted rows. Use a PNG, JPEG, BMP, WebP, or animated GIF as the background (up to 25 MB).
- Set the border color. Window borders can use the theme, follow Windows, or be turned off.

### Layout and position

- Choose a layout, set the window position, and optionally remember it. Width can follow the layout or use **Narrow**, **Wide**, or a custom value. Adjust the window height, font size, and interface scale separately.
- Hide **Browse**, **Run**, **Close**, or **Settings** in any layout. Hidden actions move to the right-click menu in the **Windows (Fluent)** style.

### Behavior

- Set the number of stored and visible history entries, hide history, or show timestamps in the Windows regional format.
- Clear the input when Run opens or close Run by clicking outside it. The taskbar icon can minimize and restore the window, close it, or be hidden.
- Enable elevation by default and choose a separate indicator panel or a shield in the input row. Enable **Ctrl + Enter** as an additional shortcut to switch privileges.

### Display language

Follow the Windows display language or choose Arabic, Chinese (Simplified or Traditional), Dutch, English, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Malay, Polish, Portuguese (Brazil), Russian, Spanish, Thai, Turkish, Ukrainian, or Vietnamese.

### Experimental

- **macOS 27 Theme (Experimental):** An optional, unofficial experimental UI mode available in the **Experimental** tab. It restyles the Run dialog and Modern Run Settings with macOS-style traffic-light controls, **Default Blur** or **Liquid Glass** (with an adjustable Clear-to-Tinted slider, 20% by default), and optional **San Francisco (SF Pro)** font detection. Because this feature is experimental and not an official theme, appearance and behavior may change in future updates.

## Platforms

Requires Windows 10 or 11 and [Windhawk](https://windhawk.net/). Smart App Control can block the unsigned DLL that Windhawk compiles locally.

## Usage and testing

### Installation

#### From the Windhawk catalog (recommended)

In Windhawk, open **Explore**, search for **Modern Run Dialog UI**, and select **Install**. [Mod page in the Windhawk catalog](https://windhawk.net/mods/modern-run-dialog-ui)

#### From source (manual)

1. Open the [mod source code](Mod/modern-run-dialog-ui.wh.cpp).
2. If the mod is already installed, open it in editing mode in Windhawk. For a new installation, select **Create a New Mod**.
3. Replace the editor contents with the full source code, select **Compile Mod**, and verify that the mod is enabled.

### Usage

Press **Win + R** to open Modern Run in place of the classic Run dialog. Type a command, an app name, or a path to a file or folder. As you type, the dialog suggests matching apps, Windows tools, and custom commands.

- **↑ / ↓** browse history and suggestions. With an empty field, press **↑** to open the history if it is enabled.
- **Tab** puts the selected item in the input so it can be edited. **Enter** runs the selected item or the text in the field.
- **Ctrl + Shift + Enter** switches privileges for this launch.
- **Shift + Enter** runs the command in a terminal.
- **Ctrl + O** opens the file picker, **Ctrl + ,** opens Modern Run Settings, and **Esc** closes the dialog.
- **Delete** removes the selected history entry. Right-click an entry to pin or remove it.

Use **Commands** in Modern Run Settings to add, edit, or remove custom commands.

### Testing

Use Node.js to run the layout, settings, and localization tests from the repository root.

```powershell
node --test Modern_Run_Dialog_UI/Tests/dialog-layout.test.mjs
