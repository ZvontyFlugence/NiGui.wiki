Here we will learn about the NiGui Window Type. The Window type allows NiGui to display a window to on the screen and to hold all of your applications controls and containers.

## Window Type
Here are all of the properties of the Window Type: <br />
```nim
Window* = ref object of RootObj
    fDisposed: bool
    fTitle: string
    fVisible: bool
    fMinimized: bool
    fWidth, fHeight: int
    fClientWidth, fClientHeight: int
    fX, fY: int
    fControl: Control
    fIconPath: string
    fOnDispose: WindowDisposeProc
    fOnCloseClick: CloseClickProc
    fOnResize: ResizeProc
    fOnDropFiles: DropFilesProc
    fOnKeyDown: WindowKeyProc
```

## Window Procedures and Methods

## Window Events
Here are all of the Events associated with the Window type
```nim
WindowDisposeEvent* = ref object window*: Window
WindowDisposeProc* = proc(event: WindowDisposeEvent)

CloseClickEvent* = ref object window*: Window
CloseClickProc* = proc(event: CloseClickEvent)

ResizeEvent* = ref object window*: Window
```