# Task 4 - Images long-term memory

## Outline

This task presents participants with a single probe stimulus (a picture) on each trial. Participants have to indicate whether the probe stimulus has appeared in a previous array or not, and how certain they are of their answer.  
If Task 2 is run before this task then the probes will be generated from that task. The non-novel probes will be taken randomly from the stimuli presented in the target array, minus any presented as probes The novel probes will be taken from the list of all images remaining after Task 2 has been completed.
If Task 2 has not been run prior to this task, then the probe images will be randomly selected from the list of all images. This is purely for debugging and unlikely to be useful in an experimental situation.

## Configuration

### `run`

Flag to include/exclude task from overall experiment

### `practice`

> [!NOTE]
> Not currently used

Flag to include/exclude practice trials

### `fixationDuration`

Duration (in ms) the fixation screen is displayed for

### `fixationPostTrial`

Duration (ms) of the blank screen after the fixation screen

### `arrayPostTrial`

Duration (ms) of the blank screen after the probe screen

### `stimulusDims`

Array contianing the dimensions of the stimuli in pixels: `[w, h]`

### `nTrialReps`

PLACEHOLDER

### `responseOptions`

Array of labels for the different response options.

---

> [!NOTE]
> The following options are only used to generate dummy stimuli when Task 2 has not been run prior to this task. In other situations they have no effect on this task.

### `nImages`

Integer specifying total number of images available.

### `nStimuli`

Array specifying the different conditions for number of items presented in the Task 2 target array (e.g. `[2, 6]`). Maximum 8.

### `timePerItem`

Array specifying the different conditions for duration (in ms) of the Task 2 target array (e.g. `[250, 500]`).  

### `consolidationTime`

Array specifying the different conditions for duration (ms) of the blank screen after the Task 2 target array  (e.g. `[0, 2000]`)

### `novelProbe`

Array specifying the different conditions for whether the probe presented was in the Task 2 target array.
An array of two values: `[true, false]`.
