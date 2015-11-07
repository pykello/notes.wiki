# Widget

## Introduction
* Encapsulates platform-specific _rendering_ and _event handling_ aspects of UI framework.
* Platform independent. Communicates with NativeWidget implementation.
* Types:
  * TYPE_WINDOW
    * Has Non-Client View
    * Decorated
    * e.g. frame window
  * TYPE_WINDOW_FRAMELESS
    * Undecorated
  * TYPE_CONTROL
    * e.g. button
  * ...

## How to create one?
```C++
// Parent
parent = new aura::Window(NULL);
// ... init parent

// Create Widget and init
widget = new Widget();
Widget::InitParams params(Widget::InitParams::TYPE_POPUP);
params.ownership = views::Widget::InitParams::WIDGET_OWNS_NATIVE_WIDGET;
params.parent = parent;
widget->Init(params);

// Use
widget->CenterWindow(gfx::Size(100, 100));
widget->CloseNow();
```
