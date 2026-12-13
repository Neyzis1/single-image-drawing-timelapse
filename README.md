# single-image-drawing-timelapse
A workflow for turning a single image into a drawing timelapse. Includes a 40-second Mona Lisa demo.

# Drawing timelapse from a single image

A workflow for turning one finished image into a drawing timelapse. The Mona Lisa demo runs for 40 seconds.

## Workflow

1. Trace the main shapes to make a rough sketch. Build a separate clean outline for the face, hands, clothing, and background.
2. Plan brush paths for each part. Use the same path to move the brush cursor and reveal the stroke. When the brush lifts, nothing new should appear.
3. Build the image in passes: sketch → clean outline → base colors → shadows and highlights. Keep the artwork aligned across every pass.
4. Push in on the face and hands while the brush is working there. Keep the layer panel fixed, then return to the full canvas.
5. Split the main layers into separate planes, pull them apart in 3D, and bring them back together. Hold on the finished artwork.

## Demo timing

- 0:00–0:06 · Rough sketch
- 0:06–0:13 · Clean outline
- 0:13–0:22 · Base colors
- 0:22–0:31 · Shadows and highlights
- 0:31–0:38 · 3D layer breakdown
- 0:38–0:40 · Finished artwork

The demo was rendered with Python and exported with FFmpeg (820 × 720, 60 fps, H.264). This is an animated reconstruction from a finished image, not a screen recording of the original painting process.
