# Using OboeTester to Test Dynamic CPU Load

[Main OboeTester Docs](https://github.com/google/oboe/tree/master/apps/OboeTester/docs)

## Overview

Audio use cases often have changing CPU workloads.
An example is a music synthesizer that may be playing 0, 1 or dozens of notes at any given time!
The CPU workload is proportional to the number of notes.
When more notes are playing, the CPU frequency and voltage may be increased to handle the extra load.
When fewer notes are playing, the CPU frequency and voltage may be decreased to save power improve battery life.

The increase in CPU frequency can sometimes take a long time, 100 msec. During this time the audio may be glitching.

OboeTester has a test called "CPU Load" that plays a tone with a workload that alternates between low and high levels.
You can hear if the audio glitches. You can also see the measured CPU utilization.

## How to Run

1. Build OboeTester from GitHub
1. Launch OboeTester
1. Tap "Extras..."
1. Tap "CPU LOAD"
1. Tap "START"

Select the CPU affinity using the checkboxes.

Change the "high" workload using the "Workload" slider.
The units are the number of analog synthesizer voices being calculated.
The synth [voice architecture](https://github.com/google/synthmark/blob/master/docs/Synthesizer.md) was copied from SynthMark.

Check the ADPF box to enable the [Android Dynamic Performance Framework](https://developer.android.com/games/optimize/adpf).
This can be enabled in Oboe apps using [stream->setPerformanceHintEnabled()](https://google.github.io/oboe/classoboe_1_1_audio_stream.html#ad588d956ff4bb9669f37ec143b94818d).

The "cores" display shows which CPU cores were recently used to run the audio workload.

## Screenshot
![Dynamic CPU Load screenshot showing changing workload and CPU utilization](https://github.com/google/oboe/assets/5175913/10b67177-8195-47cb-aff5-7662601b9e77)