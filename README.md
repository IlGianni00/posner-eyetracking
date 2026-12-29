# Gaze-contingent Posner cueing task (PsychoPy)

A Posner cueing task where the participant responds by looking at the target instead of pressing a key. Built in PsychoPy Builder.

The eye tracker is **simulated with the mouse** (PsychoPy's MouseGaze). The task has not been run with a physical eye tracker, and no participant data are included.

## Trial structure

1. **Fixation**: a cross stays on screen until gaze has been on it for 500 ms.
2. **Cue**: a central triangle points left or right for 12 frames (200 ms at 60 Hz).
3. **Target**: a green square appears 7° to the left or right. The trial ends when gaze has been on it for 100 ms.

The cue is valid on 80% of trials. There are 50 trials (10 conditions x 5 repetitions, random order within each repetition).

## How to run it

1. Open `posner_eyetracking.psyexp` in PsychoPy (made with version 2026.2.5 on Windows).
2. Set your screen width, resolution and viewing distance in Monitor Center. Stimulus sizes are in degrees of visual angle.
3. Use **Run** mode, because eye tracking needs a full-screen window.
4. Move the mouse to move the simulated gaze, shown as a black dot.

## Output

One CSV file per session is saved in `data/`. Main columns:

| Column | Meaning |
|---|---|
| `valid` | 1 = valid cue, 0 = invalid cue |
| `targetX` | target position in degrees (negative = left) |
| `targetROI.timesOn` | time from target onset to first gaze on the target, in seconds |
| `targetROI.numLooks` | number of times gaze entered the target region |
| `ITI_roi.timesOn` | time from cross onset to first gaze on the cross, in seconds |

## Using a real eye tracker

Select the device in Experiment Settings, add a calibration routine at the start of the Flow, and remove the gaze dots (`gazeDotITI`, `gazeDotTrial`).

**Note:** in version 2026.2.5, leaving the Stop field of an Eyetracker Record component empty makes the generated script stop the recording on every frame. Here it is set to 3600 s as a workaround.

## Background

Made while taking the course *Building Experiments in PsychoPy* (Sage Publications, Coursera), adapting its Posner exercise.

Thomas Giannini, December 2026
