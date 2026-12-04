# Tool windows and options

Dockable windows, dialogs, the Tools > Options page, and where to keep settings. Template code:
`ToolWindow/` and `Options/`.

## Contents

- [Tool windows](#tool-windows)
- [Theming](#theming)
- [Dialogs and messages](#dialogs-and-messages)
- [Options page](#options-page)
- [Other places to store data](#other-places-to-store-data)

## Tool windows

A tool window is a dockable pane like Object Explorer. Three parts:

**1. The pane**: a class with its own GUID that hosts a WPF control.

```csharp
[Guid("...")]
public sealed class MainToolWindow : ToolWindowPane
{
    public MainToolWindow() : base(null)
    {
        Caption = "My Extension";
        Content = new MainToolWindowControl();   // a WPF UserControl
    }
}
```

**2. Registration** on the package class.

```csharp
[ProvideToolWindow(typeof(MainToolWindow), Style = VsDockStyle.Tabbed,
    Window = EnvDTE.Constants.vsWindowKindProperties)]
```

A `Tabbed` or `Linked` window needs `Window` to dock on first open. Tested in SSMS 22.200, each
registration shown for the first time:

| Registration | Where it opened |
| --- | --- |
| `Tabbed`, no `Window` (any `Orientation`) | **Floating**, over Object Explorer |
| `Tabbed`, `Window = EnvDTE.Constants.vsWindowKindProperties` | Docked on the right, in Properties' place, even though Properties was not open. The template's choice |
| `Tabbed`, `Window = "{d114938f-591c-46cf-a785-500a82d97410}"` (Object Explorer) | A tab beside Object Explorer, which it then hides |
| `Linked`, same `Window`, `Orientation = Bottom`, `DockedHeight = 300` | Docked below Object Explorer, both visible |
| `Tabbed`, `Window = "{40ea2e6b-2121-4bb8-a43e-c83c04b51041}"` (Copilot Chat) | A tab beside Chat. Not every install shows Chat |

`ToolWindowGuids80` has no Properties member; `EnvDTE.Constants.vsWindowKindProperties` is the
Properties window's GUID, `{EEFA5220-E298-11D0-8F78-00A0C9110057}`. Find the GUID of any other
window with UI Automation: its `ViewPresenter` element's AutomationId is `ST:0:0:{guid}`.

| Setting | Effect |
| --- | --- |
| `Style = VsDockStyle.Tabbed` | A tab in the group of the window given by `Window` (table above) |
| `Style = VsDockStyle.Linked` | Docked beside the window given by `Window`, on the side given by `Orientation` |
| `Style = VsDockStyle.MDI` | Opens in the document area, like a query window. Suits wide content |
| `Style = VsDockStyle.Float` | Floating window |
| `Window = "{guid}"` | The tool window to dock with, by GUID. With Properties it worked although Properties was not open; other closed windows are untested |
| `MultiInstances = true` | Several instances, told apart by the `id` passed when showing |
| `Transient = true` | Not reopened when SSMS restarts. Use it when the content cannot be restored, for example a window bound to one connection |

The placement settings apply only the first time; after that SSMS remembers where the user put
the window.

**3. A command that shows it.**

```csharp
await package.ShowToolWindowAsync(typeof(MainToolWindow), id: 0, create: true, package.DisposalToken);
```

A command handler is synchronous, so the template starts this through `Background.Run`.

Points that cause trouble:

- SSMS can create the pane at startup, to restore a window that was open in the last session,
  before the package's `InitializeAsync` has finished. The pane's constructor and the control's
  constructor must not depend on anything `InitializeAsync` sets up. Load data in the control's
  `Loaded` event or on demand.
- The control's event handlers run on the UI thread. Fetch data in the background and come back
  to update the UI.
- A window that follows the active query window needs to know when that changes. Polling on a
  `DispatcherTimer` is crude but robust; the event-based route is `IVsMonitorSelection` /
  `IVsSelectionEvents` (`SEID_DocumentFrame` changes).
- **A hidden window is not necessarily a closed one.** See
  [Telling a close from auto-hide](#telling-a-close-from-auto-hide) below.
- XAML files in an SDK-style project with `UseWPF` are picked up automatically. The `x:Class`
  value must match the code-behind's namespace and class name.
- Avoid third-party WPF control libraries where possible. A library that another extension also
  ships, in a different version, loads once for the whole process and breaks one of the two. If
  one is needed, add `[ProvideBindingPath]` to the package.

### Telling a close from auto-hide

A window that should stop work or free memory when the user closes it cannot go by
`FRAMESHOW_Hidden` (0) alone: the same value arrives when the user pins the window to auto-hide
and every time it slides out of view. Attach a listener to the frame and read the sequence of
calls instead.

```csharp
public override void OnToolWindowCreated()
{
    base.OnToolWindowCreated();
    ThreadHelper.ThrowIfNotOnUIThread();
    ((IVsWindowFrame)Frame).SetProperty((int)__VSFPROPID.VSFPROPID_ViewHelper, new FrameNotifier(this));
}

internal sealed class FrameNotifier : IVsWindowFrameNotify3
{
    private readonly MainToolWindow _pane;
    public FrameNotifier(MainToolWindow pane) => _pane = pane;

    public int OnClose(ref uint pgrfSaveOptions)  { /* the user closed it: stop work */ return VSConstants.S_OK; }
    public int OnShow(int fShow)                    { /* see the table */           return VSConstants.S_OK; }
    public int OnMove(int x, int y, int w, int h)   => VSConstants.S_OK;
    public int OnSize(int x, int y, int w, int h)   => VSConstants.S_OK;
    public int OnDockableChange(int fDockable, int x, int y, int w, int h) => VSConstants.S_OK;
}
```

`OnToolWindowCreated` runs once per pane, when it is first created. In SSMS no other component
had set `VSFPROPID_ViewHelper` on the frame, so setting it replaces nothing.

What the listener received in SSMS 22.200, with each action done through the real title-bar
buttons:

| Action | Calls, in order |
| --- | --- |
| Close: the X, Shift+Esc (`Window.CloseToolWindow`), or `frame.CloseFrame()` from code | `OnClose`, `OnShow(10 BeforeWinHidden)`, `OnShow(0 Hidden)` |
| `frame.Hide()` from code | `OnShow(10)`, `OnShow(0)`, with **no** `OnClose` |
| Pin to auto-hide | `OnShow(0)` while `frame.IsVisible()` still returns `S_OK` |
| Auto-hidden window slides out (focus moved away) | `OnShow(0)`, `IsVisible()` still `S_OK` |
| Auto-hidden window slides in (its tab clicked, or `Show()`) | `OnShow(9 AutoHideSlideBegin)`, `OnShow(11 AutoHideSlideEnd)`, `OnShow(1 WinShown)` |
| Unpin (dock again), or show after a close | `OnShow(1 WinShown)` |
| SSMS shuts down with the window open | `OnShow(10)`, `OnShow(0)`, `OnShow(7 WinClosed)`, then the pane's `OnClose()` override and `Dispose` |

What follows from it:

- **The user's close is `OnClose`**, not `FRAMESHOW_WinClosed` (7). Value 7 came only at SSMS
  shutdown, and the listener's `OnClose` was not called then: release resources in the pane's
  `Dispose` for that case.
- **A closed window is only hidden.** Showing it again reused the same pane object, with the
  listener still attached and no second `OnToolWindowCreated`. Restart work on `OnShow(1)`.
- `OnShow(0)` with `IsVisible()` returning `S_OK` means auto-hide; with it returning anything
  else the window is hidden or closed.
- 9 and 11 arrive together at the start of a slide-in. A slide-out sends only 0.
- Other values arrive too: 12 `WinActivated` (`__FRAMESHOW3`), 13 and 14 content got and lost
  focus (`__FRAMESHOW4`, missing from the 17.14 SDK package's interop assembly). Ignore values
  you do not handle rather than treating them as errors.

## Theming

SSMS 22 has light and dark themes. A window with hard-coded colours is unreadable in one of them.
Bind colours to the shell's theme resources, which update when the theme changes:

```xml
<UserControl ...
    xmlns:vsshell="clr-namespace:Microsoft.VisualStudio.Shell;assembly=Microsoft.VisualStudio.Shell.15.0"
    Background="{DynamicResource {x:Static vsshell:VsBrushes.ToolWindowBackgroundKey}}"
    Foreground="{DynamicResource {x:Static vsshell:VsBrushes.ToolWindowTextKey}}">
```

`VsBrushes` covers the common cases (`ToolWindowBackgroundKey`, `ToolWindowTextKey`,
`WindowKey`, `WindowTextKey`, `GrayTextKey`, `ToolWindowBorderKey`). Standard WPF controls
(`Button`, `TextBox`, `ComboBox`, `DataGrid`) keep their default light appearance unless styled;
set their `Foreground`, `Background` and `BorderBrush` from the same resources, and check the
window in both themes before calling it done.

## Dialogs and messages

- **Message box**: `VsShellUtilities.ShowMessageBox(package, message, title, OLEMSGICON.OLEMSGICON_INFO, OLEMSGBUTTON.OLEMSGBUTTON_OK, OLEMSGDEFBUTTON.OLEMSGDEFBUTTON_FIRST)`.
  It is parented to the SSMS window correctly, which a bare `MessageBox.Show` is not.
- **Status bar**, for results that do not need acknowledging:
  `((IVsStatusbar)Package.GetGlobalService(typeof(SVsStatusbar))).SetText("...")`.
  Prefer it over a message box for "done" and "nothing to do" messages.
- **Custom dialog**: derive the window from `Microsoft.VisualStudio.PlatformUI.DialogWindow`
  instead of `Window` and call `ShowModal()`. It is centred on and owned by the SSMS main window
  and behaves correctly with the shell's modal state.
- **Output pane**, for logs and long text: the template's `Log` class.

## Options page

A page under Tools > Options is a class with public properties:

```csharp
[Guid("...")]
[ComVisible(true)]
public sealed class GeneralOptionsPage : DialogPage
{
    [Category("General")]
    [DisplayName("Rows for SELECT TOP")]
    [Description("How many rows generated SELECT TOP scripts ask for.")]
    [DefaultValue(100)]
    public int TopRowCount { get; set; } = 100;
}
```

registered on the package:

```csharp
[ProvideOptionPage(typeof(GeneralOptionsPage), "My Extension", "General", 0, 0, true)]
```

The two strings are the category (the node in the Options tree) and the page name below it.
SSMS shows the properties in a property grid and stores them in its own settings store per user.
No file handling is needed.

Reading the settings, on the UI thread:

```csharp
var options = (GeneralOptionsPage)package.GetDialogPage(typeof(GeneralOptionsPage));
```

Opening the page from a command: `package.ShowOptionPage(typeof(GeneralOptionsPage))`.

Details:

- Property types need a `TypeConverter` to and from string: `bool`, numbers, `string`, enums
  work as they are. A list or a custom class needs a converter, or is better kept in a file (see
  below) with a button on a custom page.
- Initialise properties to their defaults and repeat the value in `[DefaultValue]`.
- Validate in the setter (clamp a number to a sane range) instead of trusting the stored value.
- Read settings when they are needed instead of caching them at startup, so a change takes effect
  without a restart. `GetDialogPage` returns a cached instance, so this is cheap.
- For a custom layout instead of the property grid, override `Window` (WinForms) or derive from
  `UIElementDialogPage` and override `Child` (WPF).
- To group the page under an existing SSMS category, pass that category's name, for example
  `"SQL Server Object Explorer"`.

## Other places to store data

| Data | Where |
| --- | --- |
| A handful of simple settings | `DialogPage` properties, as above |
| Lists, templates, history, caches | Files below `Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData)\<ExtensionName>` |
| Settings the user should be able to copy between machines | A JSON or XML file below `SpecialFolder.ApplicationData` (roaming), with export and import commands |
| Secrets | Not in a settings file. Use Windows Credential Manager or DPAPI (`ProtectedData`) |

Do not write into the extension's install folder: it is replaced on every update and may be
read-only. Create data folders on first use, tolerate a missing or corrupt file by falling back
to defaults, and never let a settings problem stop the package from loading.
