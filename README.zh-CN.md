Tray
----

[English](README.md)

使用 C99 编写的跨平台、超轻量级单头文件系统托盘图标及弹出菜单实现。

本项目 fork 自 [zserge/tray](https://github.com/zserge/tray)。

支持以下平台：

* Linux/Gtk（libappindicator）
* Windows XP 或更高版本（shellapi.h）
* macOS（Cocoa/AppKit）

此外还提供一个存根实现；尝试创建托盘时会返回错误。

# 配置

`tray.h` 是单头文件实现。包含它之前，需要定义且仅定义一个平台宏：

```c
#include <stdlib.h>
#include <string.h>

#define TRAY_WINAPI 1
#include "tray.h"
```

Linux 使用 `TRAY_APPINDICATOR`，macOS 使用 `TRAY_APPKIT`。示例文件
`example.c` 会根据目标平台自动选择对应的宏。

# 演示

在支持 Makefile 的环境中，可以这样编译和运行：

```shell
make
./example
```

Linux 需要安装 `appindicator3-0.1` 的开发文件和 `pkg-config`。在 macOS
上，可以使用以下命令编译和运行：

```shell
cc -std=c99 example.c -framework Cocoa -o example
./example
```

在 Windows 上使用 MinGW-w64 编译和运行：

```shell
gcc -std=c99 example.c -lshell32 -luser32 -o example.exe
example.exe
```

示例在 Windows 上需要 `icon.ico`。在 macOS 上，示例使用 `icon.png` 作为
图像名称；请确保 AppKit 可以找到该图像。在 Linux 上，示例使用
`indicator-messages` 图标主题名称。

# 示例

以下示例假设已按“配置”部分的说明定义了平台宏：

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
  (void)item; /* 图标点击回调的参数当前为 NULL。 */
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

使用以下结构配置托盘图标和菜单：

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

* `icon` 用于指定平台对应的图标：Linux 上是图标主题名称，macOS 上是图像
  名称，Windows 上是 `.ico` 文件路径。
* `title` 是鼠标悬停在托盘图标上时显示的 UTF-8 文本。设为 `NULL` 可不显示
  标题。托盘运行期间修改该值后，调用 `tray_update()` 应用更改。
* `menu` 指向以 NULL 项结尾的菜单项数组。将某个菜单项的 `text` 设为 `"-"`
  可创建分隔线。将 `submenu` 设置为另一个以 NULL 项结尾的数组可创建嵌套菜单。
* `disabled` 用于禁用菜单项；`checked` 用于将菜单项显示为已选中。
* `cb` 是菜单项被激活时调用的回调函数。回调会收到该菜单项的
  `struct tray_menu *`；可通过其 `context` 字段访问应用程序数据。
* Windows 上点击托盘图标时会调用 `click_cb`。该回调的参数当前始终为
  `NULL`；Linux 和 macOS 尚未实现此回调。

* `int tray_init(struct tray *)` 创建托盘图标和菜单。初始化失败时返回 `-1`。
* `void tray_update(struct tray *)` 更新托盘图标或菜单。
* `int tray_loop(int blocking)` 处理一次 UI 事件；`blocking` 非零时会等待事件。
  在 Linux 和 Windows 上，事件循环停止时返回 `-1`；macOS 上的终止由 AppKit
  处理。
* `void tray_exit()` 移除托盘图标并请求终止应用程序。具体的关闭行为因平台而异。

这些函数都应在 UI 线程中调用。托盘初始化期间，`struct tray` 及其菜单结构
必须保持有效，因为菜单回调会引用原始的 `struct tray_menu` 项。

菜单数组必须以 NULL 项结尾，也就是最后一个数组元素的 `text` 字段必须为
`NULL`。

## 规划

* [x] 跨平台托盘图标
* [x] 跨平台托盘弹出菜单
* [x] 菜单分隔线
* [x] 禁用/启用菜单项
* [x] 选中/未选中菜单项
* [x] 嵌套菜单
* [ ] 菜单项图标
* [x] 使用 Objective-C Runtime 将 Objective-C 代码改写为 C（避免 Objective-C
  代码影响许多代码检查器和静态分析工具）
* [ ] 通过 `dlopen`/`dlsym` 调用 GTK 代码（使 GTK 库不可用时，程序仍能安全运行）

## 许可证

本项目采用 [MIT 许可证](http://www.opensource.org/licenses/mit-license.php)发布，
可自由集成到商业产品中。
