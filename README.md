# Worm Swim

Measure *C. elegans* swimming (thrashing) from video, in your browser. Nothing to install, and videos never leave your computer.

**Open it: https://ufwormlab.github.io/wormSwim/**

## How to use

1. Drop one or more videos on the page (MP4, MOV, WebM, AVI or Nikon `.nd2` time series). About 30 seconds at 25-30 frames per second works well.
2. Move the frame slider and check that worms, and only worms, are outlined. If not, adjust the detection settings, or drag on the image to analyze one area.
3. Check **Real frame rate**. If the video plays faster or slower than real time, every rate will be wrong until this is corrected.
4. Press **Analyze all**, then play the video to check that the line follows each body and that every dot on the graph is a real bend.
5. Look at the kymograph and the list of events below it. Click an event to jump to that moment and check it.
6. Save the results as CSV files: summary, every bend, events (off-beats and head lifts with times), angle traces, and kymographs.

## What is measured

The body midline is found in every frame. The **bend angle** is the angle between the front and back halves of the body: 0° is straight, and the sign gives the side. Which side is dorsal or ventral cannot be told from the video, so sides are called A and B.

| Result | Meaning |
|---|---|
| Thrashes, thrashes / min | One thrash is a full cycle: a bend to one side and a bend to the other. Some papers count each bend; the CSV has both. |
| Swing (°) | Change in bend angle from one extreme to the next |
| Swing CV | Variation in swing size |
| Period, Period CV | Time per thrash and how much it varies. **A lower CV means a more regular rhythm.** |
| Rhythmicity | Autocorrelation of the angle trace one period later: 1 repeats perfectly, 0 has no rhythm |
| Pauses | Times without a counted bend for longer than 1 s (or 1.5 periods, if longer) |
| Frames lost | Frames where the worm could not be measured |
| Off-beats | Moments when the body wave breaks its rhythm (see below) |
| Head lifts | Moments when the head end looks foreshortened (see below) |

### Kymograph

The local bend is measured at 15 points between 15% and 85% of the body length and drawn as color: time runs left to right, head at the top, tail at the bottom, blue and orange for the two sides. A wave travelling from head to tail appears as slanted stripes. The outer 15% at each end is not shown because the bend cannot be measured there.

### Head end

The head is taken to be **the end where the body wave starts**, judged over the whole video, and is marked with a white dot. If the wave has no clear direction, the head is reported as not found and head lifts are not counted.

### Off-beats

Each stripe is followed along the body and compared with the usual timing of that worm. An off-beat is reported, with its time, when a stripe

- is **broken**: it ends part-way along the body or jumps by more than 20% of a period,
- is **bent**: part of it is shifted by more than 10% of a period, or
- comes **early** or **late**: the interval since the previous bend differs from the usual one by more than 15% of a period.

Marks that belong together (within about one period) are reported once, so two slips less than about 1.5 periods apart may be counted as one. Nothing is reported within half a period of a missing frame or of the start or end of the video.

### Head lifts

A video taken from above does not show height. When the head is lifted (or lowered) out of the image plane, the body looks shorter and its head end looks blunter. A head lift is reported when the body looks at least 7% shorter for 0.15 s or more **and** the head end, not the tail, became blunter. Shortening at the tail, or where the end is unclear, is listed separately and not counted. **Lifting toward and away from the camera cannot be told apart**, and sideways head movements are not counted.

Bends smaller than **Smallest swing to count** (25° by default) are ignored. Use the same value for all videos you compare.

## Tested so far

Only on computer-generated videos with known answers, **not yet on real recordings compared with manual counts**. Please count a few of your own videos by hand before relying on the results.

- For separate worms (0.8-2 thrashes per second, regular and irregular, dark or bright, with noise, a pause, a well edge and debris) thrash counts matched the known values, and period CV was within about 1 percentage point.
- A video recorded by the browser with uneven frame timing gave a period CV of 3% for a perfectly regular worm. Dropped or unevenly timed frames look like irregular rhythm.
- Swing angles read about 3-8% low.

Off-beats, head end and head lifts were tested on 55 randomized 16-second videos (1-2 thrashes per second; some small, noisy, at 15 frames per second, or with a different head and tail shape):

| | Result |
|---|---|
| Head end | Correct in 55 of 55 (all swimming forward) |
| Wave slips of 15-40% of a period | 90 of 94 found; reported time within 0.25 s typically, 0.5 s at most |
| Extra off-beat marks | 3 in the 47 videos with slips, all close to a real slip; none in 8 videos without slips |
| Wave slips of 5-10% of a period (separate test) | 0 of 10 found |
| Head tilted 50-75° | All found (28 of 28 at normal size) |
| Head tilted 40-50° | 9 of 14 found |
| Head tilted 25-45° (separate test) | 0 of 5 found |
| Tail or whole-body tilts counted as head lifts | 0 of 47 |

The simulated head lift is a simple tilt of the front quarter of the body. Real head lifts may look different, for example out of focus, so **these detection rates may not hold for real videos**.
- Reading `.nd2` time series has not been tested on a real file yet.

## Limitations

- Worms that touch each other, the edge of the image or themselves cannot be measured in those frames. Results with more than 10% of frames lost are marked with ⚠ and usually undercount.
- **A worm that swims backward for most of the video gets head and tail swapped** (confirmed in simulation). Check the white dot.
- A naturally irregular rhythm also produces off-beats; that is intended. Dropped or unevenly timed frames can produce false ones.
- When worms touch, off-beats and head lifts near the contact are missed. Compare `off_beats_per_min` only between videos with few lost frames.
- Head lifts need a sharp, evenly lit outline. Worms rolling, diving as a whole or going out of focus can hide them.
- Below about 10 frames per second, fast thrashing is undercounted. Videos above 30 fps are analyzed at about 30 fps.
- The camera must be still, and worms must be clearly darker or brighter than the background.
- Worms that do not move are listed but left out of the results until ticked, because debris can look the same. **Tick paralysed worms, or group averages will be too high.**
- Some AVI codecs cannot be read by browsers. Convert those files to MP4 (H.264).

Works in current versions of Chrome, Edge, Safari and Firefox (tested in a Chromium-based browser).
