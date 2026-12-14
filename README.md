# Point on an LED strip

Move a point along an LED strip with the buttons of a micro:bit.

- Connect a NeoPixel strip to pin **P0**. The code expects 8 LEDs; change `numLeds` at the top of `main.ts` for another length.
- **A** and **B** move the point. With `ledOverflow` on, it leaves one end and comes back at the other.
- **A + B** inverts the strip: every LED lights up except the point.

## Open it in MakeCode

1. Go to [makecode.microbit.org](https://makecode.microbit.org/).
2. Click **Import**, then **Import URL**.
3. Paste `https://github.com/adrian-sliacky-gymzv/led-strip-point-microbit` and import it.
