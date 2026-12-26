Tray
----

[简体中文](README.zh-CN.md)

Cross-platform, single header, super tiny C99 implementation of a system tray icon with a popup menu.

This project is a fork of [zserge/tray](https://github.com/zserge/tray).

Works well on:

* Linux/Gtk (libappindicator)
* Windows XP or newer (shellapi.h)
* MacOS (Cocoa/AppKit)

There is also a stub implementation that returns errors on attempt to create a tray menu.

# Setup

`tray.h` is a single-header implementation. Define exactly one platform macro
before including it:

```c
#include <stdlib.h>
#include <string.h>

#define TRAY_WINAPI 1
#include "tray.h"
```

Use `TRAY_APPINDICATOR` on Linux or `TRAY_APPKIT` on macOS. The included
`example.c` selects the macro based on the target platform.

# Demo

Build with the included Makefile where supported:

```shell
make
./example
``` 

On Linux, the AppIndicator development files for `appindicator3-0.1` and
`pkg-config` are required. On macOS, compile and run with:

```shell
cc -std=c99 example.c -framework Cocoa -o example
./example
```

On Windows with MinGW-w64, compile and run with:

```shell
gcc -std=c99 example.c -lshell32 -luser32 -o example.exe
example.exe
```

The example expects `icon.ico` on Windows. On macOS it uses `icon.png` as its
image name; make the image available to AppKit. On Linux it uses the
`indicator-messages` icon theme names.

# Example

Assuming the platform macro from Setup is defined:

```c
#include <stdlib.h>
#include <string.h>
#include "tray.h"

static struct tray tray;
static int toggle_count;

static void toggle_cb(struct tray_menu *item) {
  item->checked = !item->checked;
  tray.title = item->checked ? "Enabled" : "Disabled";
  ++*(int *)item->context;
  tray_update(&tray);
}

static void quit_cb(struct tray_menu *item) {
  (void)item;
  tray_exit();
}

static void tray_click_cb(struct tray_menu *item) {
  (void)item; /* The icon click callback receives NULL. */
}

static struct tray tray = {
    .icon = "icon.ico",
    .title = "Tray example",
    .menu = (struct tray_menu[]){
        {.text = "Toggle me", .cb = toggle_cb, .context = &toggle_count},
        {.text = "-"},
        {.text = "Quit", .cb = quit_cb},
        {.text = NULL},
    },
    .click_cb = tray_click_cb,
};

int main(void) {
  if (tray_init(&tray) < 0) {
    return 1;
  }
  while (tray_loop(1) == 0) {
  }
  tray_exit();
  return 0;
}
```

# API

The tray icon and menu are configured with these structures:

```c
struct tray {
  char *icon;
  char *title;
  struct tray_menu *menu;
  void (*click_cb)(struct tray_menu *);
};

struct tray_menu {
  char *text;
  int disabled;
  int checked;

  void (*cb)(struct tray_menu *);
  void *context;

  struct tray_menu *submenu;
};
```

* `icon` selects the platform-specific icon: an icon-theme name on Linux, an
  image name on macOS, or a path to an `.ico` file on Windows.
* `title` is the UTF-8 text shown when hovering over the tray icon. It may be
  `NULL` to omit the title. Change it and call `tray_update()` to apply the new
  title while the tray is running.
* `menu` points to a NULL-terminated array of menu items. Set an item's `text`
  to `"-"` to create a separator. Set `submenu` to another NULL-terminated
  array to create a nested menu.
* `disabled` disables a menu item and `checked` displays it as checked.
* `cb` is called when the menu item is activated. The callback receives that
  item's `struct tray_menu *`; use its `context` field for application data.
* `click_cb` is called when the tray icon is clicked on Windows. Its argument
  is currently always `NULL`; this callback is not implemented on Linux or
  macOS.

* `int tray_init(struct tray *)` creates the tray icon and menu. Returns `-1`
  if initialization fails.
* `void tray_update(struct tray *)` applies changes to the icon or menu.
* `int tray_loop(int blocking)` processes one UI event, waiting when `blocking`
  is nonzero. It returns `-1` when the event loop has stopped on Linux or
  Windows; on macOS, termination is handled by AppKit.
* `void tray_exit()` removes the tray icon and requests application
  termination. The exact shutdown behavior is platform-specific.

Call these functions from the UI thread. Keep the tray and menu structures
alive while the tray is initialized; menu callbacks refer to the original
`struct tray_menu` entries.

Menu arrays must be terminated with a NULL item, e.g. the last item in the
array must have text field set to NULL.

## Roadmap

* [x] Cross-platform tray icon
* [x] Cross-platform tray popup menu
* [x] Separators in the menu
* [x] Disabled/enabled menu items
* [x] Checked/unchecked menu items
* [x] Nested menus
* [ ] Icons for menu items
* [x] Rewrite ObjC code in C using ObjC Runtime (now ObjC code breaks many linters and static analyzers)
* [ ] Call GTK code using dlopen/dlsym (to make binaries run safely if Gtk libraries are not available)

## License

This software is distributed under [MIT license](http://www.opensource.org/licenses/mit-license.php),
 so feel free to integrate it in your commercial products.

