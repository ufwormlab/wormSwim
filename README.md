# Worm Swim

Measure *C. elegans* swimming (thrashing) from video, in your browser. Nothing to install, and videos never leave your computer.

**Open it: https://ufwormlab.github.io/wormSwim/**

## How to use

1. Drop one or more videos on the page (MP4, MOV, WebM, AVI or Nikon `.nd2` time series). About 30 seconds at 25-30 frames per second works well.
2. Move the frame slider and check that worms, and only worms, are outlined. If not, adjust the detection settings, or drag on the image to analyze one area.
3. Check **Real frame rate**. If the video plays faster or slower than real time, every rate will be wrong until this is corrected.
4. Press **Analyze all**, then play the video to check that the line follows each body and that every dot on the graph is a real bend.
5. Save the results as CSV files.

## What is measured

The body midline is found in every frame. The **bend angle** is the angle between the front and back halves of the body: 0° is straight, and the sign gives the side. The two ends are not identified as head and tail, so sides are called A and B.

| Result | Meaning |
|---|---|
| Thrashes, thrashes / min | One thrash is a full cycle: a bend to one side and a bend to the other. Some papers count each bend; the CSV has both. |
| Swing (°) | Change in bend angle from one extreme to the next |
| Swing CV | Variation in swing size |
| Period, Period CV | Time per thrash and how much it varies. **A lower CV means a more regular rhythm.** |
| Rhythmicity | Autocorrelation of the angle trace one period later: 1 repeats perfectly, 0 has no rhythm |
| Pauses | Times without a counted bend for longer than 1 s (or 1.5 periods, if longer) |
| Frames lost | Frames where the worm could not be measured |

Bends smaller than **Smallest swing to count** (25° by default) are ignored. Use the same value for all videos you compare.

## Tested so far

Only on computer-generated videos with known answers, **not yet on real recordings compared with manual counts**. Please count a few of your own videos by hand before relying on the results.

- For separate worms (0.8-2 thrashes per second, regular and irregular, dark or bright, with noise, a pause, a well edge and debris) thrash counts matched the known values, and period CV was within about 1 percentage point.
- A video recorded by the browser with uneven frame timing gave a period CV of 3% for a perfectly regular worm. Dropped or unevenly timed frames look like irregular rhythm.
- Swing angles read about 3-8% low.
- Reading `.nd2` time series has not been tested on a real file yet.

## Limitations

- Worms that touch each other, the edge of the image or themselves cannot be measured in those frames. Results with more than 10% of frames lost are marked with ⚠ and usually undercount.
- Below about 10 frames per second, fast thrashing is undercounted. Videos above 30 fps are analyzed at about 30 fps.
- The camera must be still, and worms must be clearly darker or brighter than the background.
- Worms that do not move are listed but left out of the results until ticked, because debris can look the same. **Tick paralysed worms, or group averages will be too high.**
- Some AVI codecs cannot be read by browsers. Convert those files to MP4 (H.264).

Works in current versions of Chrome, Edge, Safari and Firefox (tested in a Chromium-based browser).
