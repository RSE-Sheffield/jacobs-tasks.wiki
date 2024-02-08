# Task 2 - Images working memory

## Outline

placeholder

## Config

### `run`

Flag to include/exclude task from overall experiment

### `practice`

Flag to include/exclude practice trials

### `nImages`

Total number of images available

### `nPracImages`

Total number of images available for practice (not currently used)

### `nPos`

Number of potential different positions the stimuli could be in.  
Arranged equally spaced in a circle around the centre of the screen.

### `radius`

Distance of stimuli from centre of screen.

### `radiusJitter`

Array of values

### `angleJitter`

### `fixationDuration`

Duration (in ms) the fixation screen is displayed for

### `fixationPostTrial`

Duration (ms) of blank screen after the fixation screen

### `consolidationTime`

Duration (ms) of blank screen after the target array screen

### `stimulusDims`

### `nStimuli`

Number of items presented on the target array screen. Maximum 8.
Can be a single number (e.g. `5`) or an array of numbers of items (e.g. `[2, 6]`)  

### `timePerItem`

Duration (in ms) of the target array screen.
Can be a single number (e.g. `500`) or an array of numbers of items (e.g. `[250, 500]`)  

### `novelProbe`

Whether the probe presented was in the target array.
An array of two values: `[true, false]`.
Can be changed, but not advised.

### `nTrialReps`

Number of times the list of trials will be repeated.
The number of trials in the list is calculated by multiplying the number of items in:

- nItems
- timePerItem
- probePresent
e.g. if there are two items in each then the number of items in the list will be 2 * 2 * 2 = 8  
Additionally:
- If the Meta-Capacity flag is set then 2x trials (is this correct?)
- If the feedback flag is set then 2x trials

### `responseOptions`

Array of labels for the different response options

### `metaCapacity`

Flag setting whether meta-capacity prompts are presented in the trial

### `metaOptions`

Array of different meta-capacity prompts to be used:

- `"number"`: Prompt asking participants to indicate how many items they think they will be able to recall
- `"letter"`: Prompt asking participants to find and click in the letter A
- `"delay"`: Add a delay in place of the prompt

### `metaLetters`

Array of letters that can be presented in the `"letters"` prompt

### `metaDuration`

### `feedback`

Flag setting whether feedback is presented after the trial

### `showFeedbackOptions`

### `feedbackDuration`

### `feedbackImgs`

### `adaptiveEncode` / `adaptiveConsol`

#### `use`

#### `regTIme`

#### `adaptTimes`

### `adaptLookBack`

### `adaptivePlaceholder`

## Data

Data for task 2 are recorded in rows with `Screen` == probe and `Task` == 2  
Columns of interest include:

- Probe_present [true or false]
- Correct_response [expected response, 0: yes or 1: no]
- Button_pressed [actual response, 0: yes or 1: no]
- Correct [true or false]
- RT
- Probe_colour
- nTargets
