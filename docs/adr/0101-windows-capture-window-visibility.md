# ADR-0101: Windows capture discoverability and covered window-mode frames

Date: 2026-12-03
Status: Accepted; Windows capture acceptance pending

## Context

Two Windows capture failures share the model window's presentation choices:

- Pet mode used `WS_EX_TOOLWINDOW` whenever the taskbar icon was hidden. OBS,
  Bilibili Live and other window-capture tools filter that style out, so the
  model never appeared in their window list. The workaround was to enable the
  taskbar icon or switch to window mode, both of which change the desktop
  presentation the user asked for.
- Window mode uses a blt (`DXGI_SWAP_EFFECT_DISCARD`) HWND swap chain. When a
  fullscreen game covers the window, `Present` returns
  `DXGI_STATUS_OCCLUDED`. The session treated that as a temporary failure,
  backed off and stopped presenting, so a capture tool kept reading the last
  frame even though the runtime and gamepad input continued. The captured cat
  appeared to stop responding until the game released the foreground.

## Decision

- Pet mode is an owned window. A hidden top-level owner window is created on the
  same thread and passed as `hWndParent`; the model itself never carries
  `WS_EX_TOOLWINDOW`. Ownership keeps it off the taskbar and out of Alt-Tab,
  while ordinary `EnumWindows`-based capture tools can still list it.
- `WS_EX_APPWINDOW` remains the only taskbar bit. Hiding the icon clears it and
  leaves ownership in place; showing it sets the bit without adding a tool
  window style.
- Window mode treats `DXGI_STATUS_OCCLUDED` as a presentation status, not a
  failure: the frame loop keeps drawing and calling `Present`. Window mode is a
  capture mode, so keeping the capture source current is worth the GPU work
  while another window covers it. Pet mode keeps the existing temporary
  presentation handling because its flip-model composition swap chain is not
  the window-mode capture path.
- The owner HWND lives exactly as long as its model HWND. Destruction removes
  the model first, then the owner, so no intermediate unowned taskbar window
  can appear. Replacement windows get their own owner.

## Consequences

- Capture tools no longer need the taskbar icon or window mode merely to see the
  pet window. The transparent DirectComposition surface still depends on the
  capture tool supporting Windows Graphics Capture; tools limited to GDI/BitBlt
  continue to use window mode's opaque key-color presentation.
- Window mode keeps producing frames while covered. This can consume GPU while
  a fullscreen game is in front, which is the accepted cost of staying a live
  capture source.
- No configuration, protocol, runtime snapshot or macOS behavior changes.

## Verification

- The overlay tests pin the pet window's owner, the absence of
  `WS_EX_TOOLWINDOW`/`WS_EX_APPWINDOW` while the taskbar icon is hidden, and the
  existing taskbar toggle.
- Windows acceptance still has to confirm Bilibili Live and OBS list the pet
  window, capture it through Windows Graphics Capture, and keep updating window
  mode while a fullscreen game covers it. This was not run in the change's
  environment (no Windows capture tool or Rust toolchain was available), so the
  acceptance item stays open.

## Rejected alternatives

- Show the taskbar icon by default: adds a taskbar entry users did not ask for
  and does not help game capture.
- Keep `WS_EX_TOOLWINDOW` and rely on the taskbar setting: leaves the product
  unusable for capture in its default state.
- Switch window mode to a flip-model swap chain so `DXGI_STATUS_OCCLUDED`
  cannot occur: breaks the BitBlt path window mode exists to provide.
- Stop rendering while covered and rely on the next visible frame: freezes the
  captured image, which is the reported failure.
