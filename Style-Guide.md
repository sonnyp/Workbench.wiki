# User Interface

### General Principles

* Follow the [GNOME HIG Writing Style](https://developer.gnome.org/hig/guidelines/writing-style.html)
* Use Adwaita's [Style Classes](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1-latest/style-classes.html)
* Mark user-visible strings as translatable (e.g. `_("Example")`)
* Prefer high-level widgets like `Adw.StatusPage` and `Gtk.Stack`
* Prefer properties like `Gtk.Box:spacing` to `Gtk.Widget:margin-top` for layout
* Avoid hard-coded height and width, except for e.g. images with fixed geometry
* Prefer HIG terms (Radio Groups, Checkboxes) over technical ones (Checkbuttons)

## CSS

### General Principles

* Use Adwaita's [Named Colors](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1-latest/named-colors.html)
* Use Adwaita's [Style Classes](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1-latest/style-classes.html)

### Formatting

* Use 2-space indentation for all elements
* Use one space between colon and values (e.g. `property-name: value;`)
* Use double-quotes for strings (e.g. `"quoted"`)

## Blueprint

### Formatting

* Use 2-space indentation for all elements
* Use one space between colon and values (e.g. `property-name: value;`)
* Use double-quotes for strings (e.g. `"quoted"`)
* Mark user-visible strings as translatable (e.g. `_("Example")`)

### Child Widgets

```js
// OK
Parent {
  child: Box {
    property-name: value;
  };
}

// NOT OK
Parent {
  child:
    Box {
      property-name: value;
    };
}
```

## GtkBuilder XML

Prefer [Blueprint](#blueprint) when possible.

### General Formatting

* Use 2-space indentation for all elements
* Use double-quotes for attributes (e.g. `<foo bar="baz">`)
* Place all tags on their own line, except elements with single-line values like `<property>`

# Programming

Use properties (eg `widget.sensitive`) over methods (eg `widget.set_sensitive`)

## JavaScript

### General Principles

* Prefer `async`/`await`
* Use ESModules for imports
* Do not use `async` signal handlers, instead use `myFunction().catch(logError)`
* camelCase for functions for example `function openFile`
* snake_case for variables/constants for example `const button_ok`
* Use named functions except for inline callbacks where you should use anonymous functions

### General Formatting

* Use 2-space indentation for all elements

## Vala

Please see existing code, or ask. Add anything you learn here.

### General Principles

* ...

### General Formatting

* ...