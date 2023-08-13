# WebKitGTK

* [x] WebView https://github.com/sonnyp/Workbench/issues/276

# GtkSoureView

* [x] SourceView https://github.com/sonnyp/Workbench/issues/383

# Libadwaita

* [x] `AboutWindow` https://github.com/sonnyp/Workbench/issues/283
* [x] `Animation` https://github.com/sonnyp/Workbench/issues/284
* [x] `Avatar` https://github.com/sonnyp/Workbench/pull/197
* [x] `Banner` https://github.com/sonnyp/Workbench/issues/285
* [x] `ButtonContent` https://github.com/sonnyp/Workbench/issues/286
* [x] `Clamp` https://github.com/sonnyp/Workbench/issues/287
* [x] `HeaderBar` https://github.com/sonnyp/Workbench/pull/260
* [x] `MessageDialog` https://github.com/sonnyp/Workbench/pull/211
* [x] `PreferencesWindow https://github.com/sonnyp/Workbench/issues/288
* [x] `SplitButton` https://github.com/sonnyp/Workbench/issues/289
* [x] `StatusPage` https://github.com/sonnyp/Workbench/issues/290
* [x] `TabView` / `TabBar` / `TabOverView` https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/class.TabView.html
* [x] `Toast` / `ToastOverlay`
* [x] `ViewSwitcher` https://github.com/sonnyp/Workbench/pull/236
* [x] `Carousel`

Deprecated (or soon)


- ~`Squeezer`~
- ~`Flap`~
- ~`Leaflet`~

# GTK

* [ ] ~`AlertDialog`~ Adw.MessageDialog
* [x] `Box`
* [x] `Button` https://github.com/sonnyp/Workbench/pull/198
* [x] `Calendar`
* [ ] `CenterBox` https://github.com/sonnyp/Workbench/issues/367
* [x] `CheckButton`
* [x] `ColorDialog` / `ColorDialogButton`
* [x] `DropDown`
* [x] `EditableLabel` https://github.com/sonnyp/Workbench/issues/384
* [x] `EmojiChooser` https://github.com/sonnyp/Workbench/issues/380
* [x] `Entry` / `PasswordEntry` / `SearchEntry`
* [ ] ~`Expander`~ old pattern
* [ ] `FileDialog` https://github.com/sonnyp/Workbench/issues/382
* [x] `FlowBox` https://github.com/sonnyp/Workbench/issues/381
* [x] `FontDialog` / `FontDialogButton` https://github.com/sonnyp/Workbench/pull/244
* [x] `Grid` 
* [ ] `Image` https://github.com/sonnyp/Workbench/issues/415
* [ ] ~`Inscription`~
* [x] `Label` https://github.com/sonnyp/Workbench/issues/385
* [x] `LevelBar` 
* [x] `LinkButton` https://github.com/sonnyp/Workbench/issues/416
* [ ] List Box
  * [ ] `GtkListBox`
  * [ ] `GtkListBoxRow`
  * [ ] `AdwActionRow`
  * [ ] `AdwEntryRow`
  * [ ] `AdwExpanderRow`
  * [ ] `AdwPasswordEntryRow`
  * [ ] `AdwEntryRow`
  * [ ] `AdwComboRow`
* [x] `MenuButton` https://github.com/sonnyp/Workbench/issues/417
* [x] `Overlay`
* [x] `Picture`
* [x] `Popover` https://github.com/sonnyp/Workbench/pull/249
* [x] `ProgressBar`
* [x] `Revealer`
* [x] `Scale` / `ScaleButton` https://github.com/sonnyp/Workbench/issues/418
* [ ] `ScrolledWindow` https://github.com/sonnyp/Workbench/issues/419
* [x] `SearchBar` https://github.com/sonnyp/Workbench/issues/338
* [x] `Separator` https://github.com/sonnyp/Workbench/issues/420
* [x] `SpinButton` 
* [x] `GtkSpinner` https://github.com/sonnyp/Workbench/pull/199
* [x] `Stack` 
* [x] `StackSidebar` (part of `Stack`)
* [x] `Switch` https://github.com/sonnyp/Workbench/pull/195
* [ ] ~`Text`~
* [x] `ToggleButton`
* [x] `Tooltip` https://github.com/sonnyp/Workbench/issues/422
* [ ] `UriLauncher` https://github.com/sonnyp/Workbench/issues/390
* [x] `Video`
* [x] `Window`

# libportal

* [x] `access_camera` / `is_camera_present`
* [ ] ~`add_notification` / `remove_notification`~ possibly duplicate with `Gio.Notification`
* [x] `compose_email`
* [ ] `create_remote_desktop_session`
* [x] `create_screencast_session`
* [x] `get_user_information`
* [x] `location_monitor`
* [ ] ~`open_directory`~ Gtk FilDialog
* [ ] ~`open_file`~ Gtk FileDialog
* [ ] ~`open_uri`~ Gtk uri_launcher
* [x] `pick_color`
* [ ] `prepare_print` / `print_file`
* [ ] ~`request_background`~
* [ ] `save_file` / `save_files`
* [ ] `session_inhibit` / `session_uninhibit`
* [ ] `session_monitor`
* [ ] `set_background_status`
* [x] `set_wallpaper`
* [ ] ~`spawn`~
* [x] `take_screenshot`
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