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

## NativeWidget

```Widget::Init()``` creates it:
```C++
void Widget::Init(const InitParams& in_params) {
    ...
    native_widget_ = CreateNativeWidget(params, this)->AsNativeWidgetPrivate();
    ...
}
```

We can access it:
```C++
gfx::NativeView Widget::GetNativeView() const {
  return native_widget_->GetNativeView();
}

gfx::NativeWindow Widget::GetNativeWindow() const {
  return native_widget_->GetNativeWindow();
}
```

Widget delegates calls to it:
```C++
gfx::Rect Widget::GetRestoredBounds() const {
  return native_widget_->GetRestoredBounds();
}

void Widget::CenterWindow(const gfx::Size& size) {
  native_widget_->CenterWindow(size);
}
```
