# WebKitGTK

* [x] WebView https://github.com/sonnyp/Workbench/issues/276

# GtkSoureView

* [ ] SourceView 

# Libadwaita

* [ ] `AboutWindow` https://github.com/sonnyp/Workbench/issues/283
* [ ] `Animation` https://github.com/sonnyp/Workbench/issues/284
* [x] `Avatar` https://github.com/sonnyp/Workbench/pull/197
* [ ] `Banner` https://github.com/sonnyp/Workbench/issues/285
* [ ] `ButtonContent` https://github.com/sonnyp/Workbench/issues/286
* [ ] `Clamp` https://github.com/sonnyp/Workbench/issues/287
* [ ] `HeaderBar` https://github.com/sonnyp/Workbench/pull/260
* [x] `MessageDialog` https://github.com/sonnyp/Workbench/pull/211
* [ ] `PreferencesWindow https://github.com/sonnyp/Workbench/issues/288
* [ ] `SplitButton` https://github.com/sonnyp/Workbench/issues/289
* [ ] `StatusPage` https://github.com/sonnyp/Workbench/issues/290
* [ ] `TabView` / `TabBar` / `TabOverView` https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.TabView.html
* [x] `Toast` / `ToastOverlay`
* [x] `ViewSwitcher` https://github.com/sonnyp/Workbench/pull/236

Deprecated (or soon)

- ~`Carousel`~
- ~`Squeezer`~
- ~`Flap`~
- ~ `Leaflet`

# GTK

* [ ] ~`AlertDialog`~ Adw.MessageDialog
* [x] `Box`
* [x] `Button` https://github.com/sonnyp/Workbench/pull/198
* [x] `Calendar`
* [ ] `CenterBox`
* [ ] `CheckButton`
* [ ] `ColorDialog` / `ColorDialogButton`
* [ ] `DropDown`
* [ ] ~`EditableLabel`~
* [ ] `EmojiChooser`
* [ ] `Entry` / `PasswordEntry` / `SearchEntry`
* [ ] `Expander`
* [ ] `FileDialog`
* [ ] `FlowBox`
* [ ] `FontDialog` / `FontDialogButton` https://github.com/sonnyp/Workbench/pull/244
* [ ] `Grid` 
* [ ] `Image`
* [ ] ~`Inscription`~
* [ ] `Label`
* [ ] `LevelBar`
* [ ] `LinkButton`
* [ ] List Box
  * [ ] `GtkListBox`
  * [ ] `GtkListBoxRow`
  * [ ] `AdwActionRow`
  * [ ] `AdwEntryRow`
  * [ ] `AdwExpanderRow`
  * [ ] `AdwPasswordEntryRow`
  * [ ] `AdwEntryRow`
  * [ ] `AdwComboRow`
* [ ] `MenuButton`
* [ ] `Overlay`
* [ ] `Picture`
* [ ] `Popover` https://github.com/sonnyp/Workbench/pull/249
* [ ] `ProgressBar`
* [ ] `Revealer`
* [ ] `Scale` / `ScaleButton`
* [ ] `ScrolledWindow`
* [ ] `SearchBar`
* [ ] `Separator`
* [ ] `SpinButton`
* [ ] `GtkSpinner` https://github.com/sonnyp/Workbench/pull/199
* [ ] `Stack`
* [ ] `StackSidebar`
* [x] `Switch` https://github.com/sonnyp/Workbench/pull/195
* [ ] `Text`
* [ ] `ToggleButton`
* [ ] `Tooltip`
* [ ] `UriLauncher`
* [ ] `Video`
* [x] `Window`

# libportal

* [ ] `access_camera` / `is_camera_present`
* [ ] ~`add_notification` / `remove_notification`~ possibly duplicate with `Gio.Notification`
* [ ] `compose_email`
* [ ] `create_remote_desktop_session`
* [ ] `create_screencast_session`
* [ ] `get_user_information`
* [ ] `location_monitor`
* [ ] `open_directory`
* [ ] `open_file`
* [ ] `open_uri`
* [ ] `pick_color`
* [ ] `prepare_print` / `print_file`
* [ ] ~`request_background`~
* [ ] `save_file` / `save_files`
* [ ] `session_inhibit` / `session_uninhibit`
* [ ] `session_monitor`
* [ ] `set_background_status`
* [ ] `set_wallpaper`
* [ ] ~`spawn`~
* [ ] `take_screenshot`
* [ ] `trash_file`
* [ ] ~`update_install` / `update_monitor`~

# GLib

We shouldn't have entries for these directly but they should be used by other entries

* [ ] `DateTime` / `TimeZone`
* [ ] `Timer`
* [ ] `Uri`
* [ ] `Variant`
* [ ] base64
* [ ] file path `buil_filename`, `build_path`, `filename_from_uri`, `path_get_basename`, `path_get_dirname`, ...
* [ ] random utils

# Gio

We shouldn't have entries for these directly but they should be used by other entries

* [ ] Stream
* [ ] DBus
* [ ] GFile
  * [ ] enumerate_chidren
  * [ ] ... https://docs.gtk.org/gio/iface.File.html
* [ ] GFile monitor
* [ ] actions
* [ ] sub-process


# Medium-priority

* [ ] `GtkDrawingArea`
* [ ] `GtkGLArea`

# Low-priority

* [ ] `AdwBin`
* [ ] `AdwSwipeTracker`
* [ ] `GtkColumnView`
* [ ] `GtkBuilder`
* [ ] `GtkCssProvider`
* [ ] ~`GtkFrame`~
* [ ] `GtkNotebook`
* [ ] `Paned`
* [ ] `Shortcut` / `ShortcutWindow` / ...
* [ ] libportal `dyanmic_launcher`