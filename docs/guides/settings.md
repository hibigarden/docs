# Settings

Open Settings from the command palette or top bar. Choose a page in the sidebar, or search below **Back to app** for a setting or enabled addon.

In the command palette, open **Edit keyboard shortcuts**, **Choose colorscheme**, **Markdown flavor**, or **Show sidebar view** to browse related commands. You can also search for a command inside these submenus by name from the main palette.

Use the sidebar button or `Cmd/Ctrl+/` to collapse or expand settings navigation. In a narrow window, it opens over the page and closes when you choose a page or search result. Press Escape or click outside to dismiss it.

## Editor and appearance

Use **Editor** for [tabs, default view, and spell check](editing.md). Use **Appearance** to change [colorschemes](colorschemes.md), the toolbar, and cursor style.

Under **Editor → Modal editing**, Hibi shows the current modal addon and explains how switching works. Hibi allows only one modal addon at a time. Enabling another modal addon asks before disabling the current one. Disabling a modal addon never enables another one automatically.

Turn on **Focus outlines** under **Appearance → Focus** if you want borders around focused buttons and navigation. To reduce animations, enable your system's reduced-motion setting.

Hover over a control briefly to see its compact help tooltip, or reach it with keyboard navigation. Moving away, clicking, typing, or hiding the control dismisses the hint.

**Lowercase interface** displays app text in lowercase without changing documents, typed values, code, or case-sensitive commands.

Under **Appearance → Window**, set **Status bar** to **Show**, **Auto-hide**, or **Hide**. Auto-hide reveals the bar when you move to the bottom edge of the editor or focus one of its controls.

On Linux, turn on **Hide window controls** in the same section to hide the minimize, maximize, and close buttons in Hibi and addon windows that use Hibi’s top bar. After saving a change that needs a restart, choose **Restart Hibi** in the dialog to apply it now, or **Later** to keep writing. Hibi asks about unsaved changes before restarting. The setting is off by default.

The top bar and its document tabs stay visible while you type. Turn on **Hide top bar while typing** in the same section to fade it while you write; the bar returns when you pause or move the pointer to the top of the window.

**Zen mode** hides navigation, toolbars, and status while you write. Use **Enter zen mode** in the command palette or turn it on in Appearance. Leave with the exit button at the top or **Exit zen mode** in the palette. Your previous layout returns when you leave. You can assign a shortcut under Hotkeys.

## Running in the background

Under **About → General**, turn on **Keep Hibi running in the background** to keep your edits and enabled addons running when you close the main window. This setting is off by default on macOS, Windows, and Linux, and no menu bar or tray icon appears while it is off. With it off, closing behaves as before: Windows and Linux quit after the last window closes, and macOS keeps the app available from the Dock.

When enabled, closing hides the window without discarding unsaved text. Use **Open Hibi** in the menu bar or tray menu to restore the same window, or launch Hibi again. **New quick note** appears when the Quick note addon is enabled, and **Settings** opens the app settings. On Windows, clicking the notification-area icon opens Hibi; on macOS, clicking the menu bar icon opens its menu. Linux tray availability and clicks depend on your desktop environment and its indicator support.

Choose **Quit** from the tray or app menu to stop Hibi. Use `Cmd+Q` on macOS or `Ctrl+Q` on Linux. On Windows, `Ctrl+Q` is available only while background mode is enabled. Hibi still asks about unsaved changes and checks for external file changes when you save. Cancelling keeps Hibi and your edits open. Background mode does not open Hibi at login or hide its Dock icon. See [running in the background](../features/background.md) for more details.

## Autosave

Autosave is on by default and saves two seconds after you stop typing. Turn it off or change the wait under **Editor**. If you turned it off, it stays off, including after a crash. If Hibi cannot read this setting when it starts, autosave starts off and you can keep editing; your saved choice is not changed, and the next launch reads it again. If a change cannot be saved, Hibi says so and keeps the previous setting. New notes and remote drafts need one manual save to choose a local destination.

Open files keep their autosave timers when you switch tabs. Each file saves after its own typing delay.

If another app changes the file, autosave pauses. Save manually to review the conflict. Autosave also leaves a read-only file alone and tells you; it tries again once the file can be changed.

Each save takes a moment on a very large note, so Hibi waits longer between saves there. Your text is still [kept for recovery](#getting-back-unsaved-text) in between.

## Getting back unsaved text

If Hibi is killed, crashes, or your computer loses power, Hibi can offer recent copies of your unsaved text the next time you open it. Hibi lists each note with its folder, when the text was written, and its size. You can restore it, discard it, or decide later, and Hibi asks again at the next launch.

Restoring opens your text as unsaved changes. If the file still holds the text your edits began from, Hibi opens that note and leaves the file unchanged until you edit or explicitly save it. With autosave enabled, its status says **Autosave · waiting for an edit** until you edit or save the note. Addon saves also wait for your first edit; your own **Save** accepts the recovered text immediately. Switching views or opening a split pane does not resume autosave. Autosave resumes after your first edit if enabled. The recovery copy continues protecting the untouched text, including when **Open unsaved text at launch** opens it for you. If the file has changed or is gone, Hibi opens a separate note named `note (recovered).md`, so you can compare them and choose what to keep.

Hibi writes copies about once a second while you type in small notes. Large notes can wait up to 30 seconds between writes, plus the time needed to write the copy. A sudden stop can lose changes since the last complete copy. If Hibi cannot keep a copy, it tells you to save the note. A saved note or one you close with **Don't save** leaves no copy behind. If another program is holding a copy's file, Hibi removes it at a later launch and never offers it again.

These copies are plain text in Hibi's app data, readable only by your user account. They are never stored beside your notes, but backups of your user folder, such as Time Machine, can include them. Spotlight doesn't index their text. Under **Editor → Saving** you can change how they work:

- **Keep unsaved text for recovery** turns them off. Turning it off deletes the copies that are waiting.
- **Delete unclaimed copies after** sets how long a copy you haven't restored or discarded stays, from 7 days to a year, or never. Time counts from when Hibi first offered it. The default is 30 days.
- **Recovery copies size limit** bounds all the copies together, from 128 MB to 4 GB. The default is 512 MB. Past it, the oldest unclaimed copies go first. Copies of notes you have open stay, and a note too large to fit gets no copy, which Hibi tells you.
- **Open unsaved text at launch** skips the question and opens the notes for you, up to 20 at a time, by the same rules as restoring. Hibi tells you how many it opened. Any others wait in the usual list.

Lowering a limit asks first when it would delete a waiting copy, and names what would go.

## Keyboard shortcuts

Under **Hotkeys**, select a binding and press a new shortcut. Enter saves it and Escape cancels. You can clear individual shortcuts or reset them. Hibi rejects conflicts and reserved shortcuts; menus and the command palette show your current bindings.

## Sidebar views

The dropdown beside the sidebar button lists available views. Use its first item to pin or unpin a titlebar tab for the current view; you can pin up to three. **On this page** shows the document's headings and highlights your current section. See [workspaces](workspaces.md) for navigation and resizing.

The right sidebar starts collapsed with no view selected. Use **Toggle right sidebar**, then **Right sidebar views** to choose **On this page** or an enabled addon view. Choose **No view** to clear it. Its selection and width are saved separately from the left sidebar. You can assign **Toggle right sidebar** a shortcut under Hotkeys.

## Formats, syntax, and code highlighting

**Formats** lists Markdown, plain text, and enabled format addons. Open a format's settings to configure it or make Hibi its [default application](../features/file-associations.md).

Use **Syntax** to enable or disable formatting features, and **Code Highlight** to choose which programming languages receive highlighting.

With the Text extras addon enabled, write `__text__` or `<u>text</u>` to underline text. Both forms are on by default. Under **Settings → Syntax → Text extras**, turn off **Underline** to have `__text__` display as bold. Turn off **Underline tag** to show the `<u>` tags as source in Normal view.

## Addons

**Settings → Addon Manager** has three tabs. **Installed** lists built-in and installed addons and themes alphabetically; enable or disable them there. **Hibi garden** lists addons you can install. **Obsidian community** lists [Obsidian plugins and themes](#obsidian-plugins-and-themes). Enabling an addon makes its settings and formats available. **Reset all**, on the **Installed** tab, restores the default enabled addons without removing installed packages.

Enabling an addon can ask to enable its required addons too; disabling a provider leaves its consumers enabled but blocked, while documents stay editable under their existing syntax protections.

Choose a category above either list to show only features, formats, themes, or importers. Categories work together with the text filter; choose **All** to see every category. Categories without any addons in the current list are hidden. When the list has only one category, the category choices are hidden.

**UI preview** is enabled when you run Hibi in development. In a release build, enable it under **Settings → Addon Manager**, then choose **Open UI preview** from the command palette. Edit the sample text, turn on **Show red outlines** to inspect control boundaries, and enter CSS to preview changes across Hibi. Choose **Save CSS** to keep those rules after restart. If saved CSS obscures the interface, choose **Disable custom CSS** from the native Addons menu.

Click anywhere on an addon row outside its controls to read its documentation. On a addon’s settings page, click its title. The row’s enable switch and remove button work separately.

**Connects to** lists an addon's declared HTTPS hosts in its row and settings. Enabling it approves credential-free GET requests to those exact origins. Redirects outside the declared origins, requests with credentials, and requests to local or private addresses still prompt. Hibi only honors declarations in the manifest reviewed by its main process.

### Install an addon

1. Open the **Hibi garden** tab to browse [available addons](https://www.hibi.garden/addons/). Use the search box and categories to find one, then choose **Install**.
2. Or choose **Install from URL** and enter a public HTTPS Git repository or addon ZIP URL. To install from one folder, branch, tag, or commit of a GitHub repository, enter the URL of that folder on GitHub. For a local package, run **Install addon…** from the command palette.
3. Review the package details and trust notice. Each package shows **Signed by Hibi** or **Unsigned**; see [signed addons](#signed-addons). A single package uses the usual install confirmation. If Hibi finds several packages in nested folders, it lists them together with all installable packages selected. Invalid or blocked packages show a reason and cannot be selected.
4. In the review list, uncheck packages you do not want, then choose **Install selected**. Use `Tab` to move between controls and `Space` to toggle a checkbox.
5. For several packages, review each row's result and close the dialog. Enable successfully installed addons when you are ready to use them.

Required providers install before addons that depend on them. Required providers must already be installed or remain selected. Unchecking a missing provider makes its consumers unavailable with a reason; other selected packages can still install. Keep the review open to select remaining packages or retry failed rows without downloading again. A failed package does not undo successful installations. **Cancel** during installation stops pending work; closing the dialog or pressing `Escape` does the same. Completed installations remain disabled, except replacements that keep their setting. See [sideloading and sharing](../development/addons/sideloading.md#discovery-and-package-limits) for discovery limits and package layout rules.

Choose **Refresh** in the Hibi garden tab to check for new listings. New addons appear as soon as they are listed; you do not need to update Hibi. **Refresh** and **View on website** appear above the Hibi garden list. If the directory is unavailable, Hibi shows the last downloaded list when one is available.

Addons you have installed show **Installed** in the Hibi garden. When the Hibi garden lists a different version of an addon you installed, its row shows the installed version and offers **Replace**. Choose **Uninstall** to remove one; Hibi moves it to the system trash.

An addon made for an earlier version of Hibi does not run. The **Installed** tab lists it as needing an update for addon API 3: choose **Update** when the Hibi garden has a newer version, or **Uninstall**. Installing a newer version from anywhere else also replaces it.

Hibi's maintainers review every addon in the Hibi garden, and the garden signs the exact files it lists once the addon is accepted. When you install from the Hibi garden, Hibi checks that signature before installing anything, so these addons install without **Allow unsigned addons**. The listing also shows the addon's license. Hibi refuses files that do not match the listing or its signature.

The signature covers only the listed files. The same addon installed another way, such as from its repository URL or a newer commit, is checked like any other package and may be **Unsigned**.

Websites and other apps can link to an addon. A `hibi://addons/install?id=<id>` link opens the Hibi garden and asks you to confirm the installation, as usual. A `hibi://addons/open?id=<id>` link shows a built-in or installed addon without enabling it.

Only install addons you trust. Enabled addons can access your documents and workspace. Git installation requires Git on your computer; private repositories and packages that need a build are unsupported.

**Open addons folder** shows installed packages. A replacement that asks for the same access as the installed version keeps its enabled setting and restarts with the new files; your open documents stay as they are. If it asks for different access, such as new network origins, it stays disabled until you enable it. Removing a package moves it to the system trash.

### Obsidian plugins and themes

Open **Settings → Addon Manager → Obsidian community** and choose **Plugins** or **Themes**. Select a package to read its description and check compatibility. If prompted, turn on **Obsidian plugins** or **Obsidian themes**. Choose **Install** and review the source before confirming.

Go to **Installed → Obsidian** to enable a plugin or preview and apply a theme. Installing a plugin leaves it disabled. A plugin you enable can read and change your notes. Some plugins need features Hibi does not support. Only grant full computer access to plugins you trust to run programs and access files outside your workspace.

LaTeX Suite 1.14.7 can expand its built-in snippets in Normal and Source views without full computer access. In `$x$`, type `@a` after the `x` to get `$x\alpha$`. Hibi only loads snippet definitions that match the ones bundled with the plugin. Edited definitions in your settings may prevent snippets from loading.

### Signed addons

**Signed by Hibi** means Hibi signed the package and its files have not changed since. An **Unsigned** package has no signature, so Hibi cannot confirm who made it. A package whose signature does not match its files cannot be installed.

Hibi installs only signed addons by default. To install an unsigned addon, turn on **Allow unsigned addons** under **Settings → Addon Security**, confirm, and then install the addon again. Unsigned addons can run code with access to your documents, so only allow them from people you trust. Addons you already installed keep working when the setting is off, and unsigned ones show **Unsigned** in their row.

**Check for revoked addons** is on by default. Once a day, Hibi downloads a small signed list of addons that should no longer run; it sends no information about your addons. Hibi disables an installed addon that appears on the list, explains why in its row, and keeps it disabled while it stays on the list. Revoked versions cannot be installed. Turning the setting off stops the daily download, but addons already on the list stay disabled. If an addon is later removed from the list, it stays disabled until you enable it.

## Notifications

Under **Appearance → Notifications**, choose where notices appear and how long they stay. **Show preview** lets you try the settings. Hovering over or focusing a notice pauses its timer.

Some notices lead to related settings. For example, clicking **A Hibi update is available** opens the update section in **About**. These notices show their destination as a button and highlight when you point at them. Clicking a notice follows it and closes the notice.

Run **Focus notifications** from the command palette to move keyboard focus to the newest notice. Press `Enter` to follow it or `Escape` to dismiss it; focus returns to where you were. Arrow keys and `Tab` move between notice buttons, and `Tab` past the last one also returns focus. Notices never take focus on their own, and `Tab` from elsewhere does not move into them. The command has no shortcut by default; assign one under **Hotkeys**.

## If the editor fails

Choose **Save a copy** on the recovery screen to keep the draft Hibi still has in memory, then try **Reload Hibi**. The recovered copy may not include your latest changes. **Error details** shows information you can copy when reporting a problem; Hibi does not send it automatically.

## App details and licenses

Under **About → Updates**, choose **Beta (stable)** for numbered releases, or **Nightly (bleeding edge)** to also receive daily builds that may be broken. Betas normally pass every required check on every platform, but maintainers can force a beta with failed checks; its release notes disclose the override. Beta is the default. The choice applies across workspaces and stays saved after restarting. Installs that followed the old recommended nightly move to Beta, and installs that followed every nightly move to Nightly.

Some releases have downloads for only the platforms whose installers passed verification. Automatic updates stay on the last release with complete verified installers for every platform. See [releases and nightly builds](../development/core/releases.md#partial-releases-and-automatic-updates) for details.

While Hibi is open, installed builds check for updates every six hours by default. Use **Check frequency** to choose one, six, twelve, or twenty-four hours. **Check for updates on startup** also checks shortly after Hibi opens; it is on by default and can be turned off without changing the chosen frequency. **Check now** checks immediately. Choose **Download update** when a newer build is available, then **Restart and install** on macOS, Windows, or a Linux AppImage. Hibi asks you to save or discard unsaved edits before restarting; cancelling keeps the app open. Back up your documents before using a nightly.

On macOS, install Hibi in Applications once. Later updates replace the installed app when you choose **Restart and install**. Downloads are verified before installation. Development builds and Linux builds outside an AppImage cannot update themselves. To update a Debian or Flatpak install, download the newer package for your architecture from the release page and install it over the current one:

```sh
sudo apt install ./hibi-<version>-linux-x64.deb
flatpak install --user ./hibi-<version>-linux-x64.flatpak
```

Use the `arm64` package on 64-bit ARM computers. The Flatpak needs [Flathub](https://flathub.org/setup) set up so it can download its runtime.

Switching channels does not downgrade your installed version. If no build is available yet, or a check or download fails, you can retry from this page.

**Workspace settings** is pinned below search. **Editing**, **Interface**, **Addons**, and **Addon settings** each have their own section. Enabled addon pages appear under Addon settings by default; addons can place pages in another section. **About**, **Credits**, and **Diagnostics** (when enabled) follow in a section without a heading. App and Electron versions appear after the last page.

**About** shows the app version and creator. It links to the [documentation](https://docs.hibi.garden), [issue tracker](https://github.com/schmayterling/hibi/issues), [source repository](https://github.com/schmayterling/hibi), [Discord community](https://discord.gg/v9r4cABUP2), and [sponsor page](https://github.com/sponsors/schmayterling). Open **Credits**, then select a license to read its full notice offline. Type in the filter to find a license by package name, version, or license type. Clear the filter to restore the full list.
