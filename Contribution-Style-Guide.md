# User Interface

## CSS

### General Principles

* Use Adwaita's [Named Colors](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1-latest/named-colors.html)
* Use Adwaita's [Style Classes](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1-latest/style-classes.html)

### General Formatting

* Use 2-space indentation for all elements

## Blueprint

### General Formatting

* Use 2-space indentation for all elements

### Child Widgets

```
// OK
child: Box {

}

// NOT OK
child:
  Box {
  }
```

## GtkBuilder XML

Prefer [Blueprint](#blueprint) when possible.

### General Formatting

* Place all tags on their own line, except elements with single-line values like `<property>`
* Use 2-space indentation for all elements


# Programming

## JavaScript

### General Principles

* Prefer `async`/`await` whenever possible
* Use ESModules for imports

### General Formatting

* Use 2-space indentation for all elements

## Vala

Please see existing code, or ask. Add anything you learn here.

### General Principles

* ...

### General Formatting

* ...