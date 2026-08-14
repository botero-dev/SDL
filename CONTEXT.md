# MouseWheel Source Detection

## Overview

This document tracks the progress of adding `SDL_MouseWheelSource` detection across all platform backends. The `SDL_MouseWheelSource` enum was added in commit `1ef5cb4` with the `SDL_SendMouseWheel` signature now accepting a 6th `source` parameter.

## Enum Definition (SDL_mouse.h)

```c
typedef enum SDL_MouseWheelSource
{
    SDL_MOUSEWHEEL_SOURCE_UNSPECIFIED,    // The system didn't provide source info
    SDL_MOUSEWHEEL_SOURCE_WHEEL,          // Event comes from wheel rotation
    SDL_MOUSEWHEEL_SOURCE_TOUCH,          // Event comes from touchpad two-finger gesture
    SDL_MOUSEWHEEL_SOURCE_CONTINUOUS,     // Event comes from other continuous scrolling source
    SDL_MOUSEWHEEL_SOURCE_WHEEL_TILT,     // Event comes from mouse wheel being tilted sideways
} SDL_MouseWheelSource;
```

## Backend Status

| Backend | File | Status | Source Detection |
|---------|------|--------|-----------------|
| **Wayland** | `src/video/wayland/SDL_waylandevents.c` | DONE | Maps `WL_POINTER_AXIS_SOURCE_*` to `SDL_MOUSEWHEEL_SOURCE_*` |
| **evdev** | `src/core/linux/SDL_evdev.c` | DONE (no-op) | Protocol limitation, stays `UNSPECIFIED` |
| **X11 (core)** | `src/video/x11/SDL_x11events.c` | DONE (no-op) | Protocol limitation, stays `UNSPECIFIED` |
| **X11 (XInput2)** | `src/video/x11/SDL_x11xinput2.c` | DONE (no-op) | Protocol limitation, stays `UNSPECIFIED` |
| **Emscripten** | `src/video/emscripten/SDL_emscriptenevents.c` | DONE (no-op) | Browser limitation, stays `UNSPECIFIED` |
| **Windows (Raw Input)** | `src/video/windows/SDL_windowsevents.c` | DONE | `SDL_MOUSEWHEEL_SOURCE_WHEEL` (filtered to mouse only) |
| **Windows (WM_POINTERWHEEL)** | `src/video/windows/SDL_windowsevents.c` | DONE | `WM_POINTERWHEEL`/`WM_POINTERHWHEEL` with `GetPointerType()` detection |
| **Windows (WM_MOUSEWHEEL)** | `src/video/windows/SDL_windowsevents.c` | DONE (no-op) | Legacy messages, stays `UNSPECIFIED` |
| **Windows (Game Input)** | `src/video/windows/SDL_windowsgameinput.cpp` | DONE | Controller scroll -> `SDL_MOUSEWHEEL_SOURCE_WHEEL` |
| **macOS (NSEvent)** | `src/video/cocoa/SDL_cocoamouse.m` | TODO | `scrollWheel:` event - no explicit source |
| **macOS (GCMouse)** | `src/video/cocoa/SDL_cocoamouse.m` | TODO | GC controller scroll, stays `UNSPECIFIED` or use `WHEEL` |

## Windows Implementation Details

### Changes Made

**1. `SDL_windowsvideo.h`** - Added function pointer:
```c
BOOL (WINAPI *RegisterPointerInputTarget)(HWND hwnd, POINTER_INPUT_TYPE pointerType, ULONG *id);
```

**2. `SDL_windowsvideo.c`** - Load `RegisterPointerInputTarget` from `USER32.DLL`:
```c
data->RegisterPointerInputTarget = (BOOL (WINAPI *)(HWND, POINTER_INPUT_TYPE, ULONG *))SDL_LoadFunction(data->userDLL, "RegisterPointerInputTarget");
```

**3. `SDL_windowsevents.c`** - Multiple changes:

a) Added message definitions:
```c
#ifndef WM_POINTERWHEEL
#define WM_POINTERWHEEL 0x0241
#endif
#ifndef WM_POINTERHWHEEL
#define WM_POINTERHWHEEL 0x0242
#endif
```

b) Added helper function to detect source from pointer type:
```c
static SDL_MouseWheelSource WIN_GetPointerWheelSource(SDL_VideoData *data, UINT32 pointerId)
{
    // Maps PT_MOUSE -> WHEEL, PT_TOUCHPAD/PT_TOUCH -> TOUCH, etc.
}
```

c) Added `WM_POINTERWHEEL` and `WM_POINTERHWHEEL` case handlers in `WIN_WindowProc`:
- Extracts pointer ID from wParam
- Calls `WIN_GetPointerWheelSource()` to detect source
- Passes source to `SDL_SendMouseWheel()`

d) Updated Raw Input path to pass `SDL_MOUSEWHEEL_SOURCE_WHEEL` (already filtered to mouse events only)

e) Updated legacy `WM_MOUSEWHEEL`/`WM_MOUSEHWHEEL` to explicitly pass `SDL_MOUSEWHEEL_SOURCE_UNSPECIFIED`

**4. `SDL_windowswindow.c`** - Added pointer input registration in `WIN_CreateWindow`:
```c
if (videodata->RegisterPointerInputTarget) {
    ULONG id = 0;
    videodata->RegisterPointerInputTarget(hwnd, PT_POINTER, &id);
}
```
Called for both external windows and newly created windows.

**5. `SDL_windowsgameinput.cpp`** - Updated controller scroll to pass `SDL_MOUSEWHEEL_SOURCE_WHEEL`

### Source Mapping

| POINTER_INPUT_TYPE | SDL_MouseWheelSource |
|--------------------|---------------------|
| `PT_MOUSE` | `SDL_MOUSEWHEEL_SOURCE_WHEEL` |
| `PT_TOUCHPAD` | `SDL_MOUSEWHEEL_SOURCE_TOUCH` |
| `PT_TOUCH` | `SDL_MOUSEWHEEL_SOURCE_TOUCH` |
| `PT_PEN` | `SDL_MOUSEWHEEL_SOURCE_WHEEL` |
| `PT_POINTER` | `SDL_MOUSEWHEEL_SOURCE_UNSPECIFIED` |

### Event Path Summary (Windows)

| Path | Message/Event | Source |
|------|--------------|--------|
| Raw Input (mouse only) | `RI_MOUSE_WHEEL` / `RI_MOUSE_HWHEEL` | `SDL_MOUSEWHEEL_SOURCE_WHEEL` |
| Pointer Wheel | `WM_POINTERWHEEL` / `WM_POINTERHWHEEL` | Detected via `GetPointerType()` |
| Legacy Wheel | `WM_MOUSEWHEEL` / `WM_MOUSEHWHEEL` | `SDL_MOUSEWHEEL_SOURCE_UNSPECIFIED` |
| Game Input | Controller scroll delta | `SDL_MOUSEWHEEL_SOURCE_WHEEL` |
