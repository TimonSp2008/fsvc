# Changelog

## 1.1.2 - Luma Key Output

- Added a dedicated **Luma Key Output** in the FreeShow clone `fsvc`: an independent, synchronized monochrome mask video output used as the Key signal on external mixers (e.g. Blackmagic ATEM Television Studio Pro HD). The normal presentation output serves as Fill.
- The mask is rendered with CSS filters on the existing render pipeline (`brightness(0) invert(1)` for grayscale, `brightness(10000%)` clamp for strict binary), generating the mask from the actually rendered presentation content so layout, position and animation are preserved.
- Configurable **Enable Grayscale Transparency**: when on, element transparency is kept as gray values (anti-aliasing preserved); when off, the mask is strictly binary black and white.
- Independent output configuration: assignable to a dedicated display/video output, identical resolution/aspect/frame rate where possible, with no change to existing output behavior.
- UI section with enable/disable, source output dropdown, display dropdown, grayscale toggle, and live mask preview. Luma outputs are excluded from `getAllOutputs()` (never presentation targets) but remain visible as a tab in Outputs settings so NDI/OMT/Blackmagic/WebRTC/RTMP can be enabled for them.

## 1.1.1 - (placeholder)

## 1.1.0 - (placeholder)
