# Task 4 - Images long-term memory

## Outline

This task presents participants with a single probe stimulus (a picture) on each trial. Participants have to indicate whether the probe stimulus has appeared in a previous array or not, and how certain they are of their answer.  
If Task 2 is run before this task then the probes will be generated from that task. The non-novel probes will be taken randomly from the stimuli presented in the target array, minus any presented as probes The novel probes will be taken from the list of all images remaining after Task 2 has been completed.
If Task 2 has not been run prior to this task, then the probe images will be randomly selected from the list of all images. The different conditions will be generated using the values in the Task 2 config file. This is purely for testing/debugging and unlikely to be useful in an experimental situation.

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

PLACEHOLDER - How does this work?

### `responseOptions`

Array of labels for the different response options.

## Data

Data for task 2 are recorded in rows with `Screen` == probe and `Task` == 4  
Columns of interest include:

- novel_probe: Was the probe presented novel (i.e. not in the memory array)? [true or false]
- probe_seen: Did the participant think the probe was in the array? [true or false]
- expected_response: The expected correct response [0: not seen or 1: seen]
- accuracy: Was the response given correct [0: no or 1: yes]
- nItems: The number of targets present on screen
- Encode_time: Value of encoding time in ms
- Consol_time: Value of consolidation time in ms
- RT: Reaction time of the response [in ms]
- response_confidence: Participant's confidence in their response [0: Sure, 1: Think, 2: Guess]

Rows where nItems, encode_time, and consol_time are balnk are when the probe presented is completely novel (i.e. it is not associated with specific trials conditions from task 2)
