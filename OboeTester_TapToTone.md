# OboeTester Tap-to-Tone

[Main OboeTester Docs](https://github.com/google/oboe/tree/master/apps/OboeTester/docs)

This test measures the combination of touch latency plus audio output latency.

It uses a microphone to record the sound of the user tapping on the screen. The tap causes the app to beep.
An audio analyzer detects the start of the tap sound and the start of the beep.
The difference in time is the tap-tone latency.

## How to Tap

This can be a bit tricky. You have to make a tapping sound with your fingernail at the same time
that you trigger a beep with your finger.

1. Press START button.
1. Tap straight down, quickly, so that your fingernail and fingertip hit at the same time.
1. You should have heard a beep as a result of the tap.
1. Wait for latency report to appear. (About one second.)

<img src="https://user-images.githubusercontent.com/5175913/126222185-83c7bc3e-0eb8-47e2-9d06-a4274db27e0b.jpg" width="500" >

The app will display the current measurement.
Underneath that is the minimum, average, and maximum latency measured.
