# Task 3 - Visual search distractor

## Outline

This task presents participants with an array of stimuli and a target colour along the bottom of the screen.  Currently each stimlus is made up of a coloured square that is covered by a bird outline mask.
Participants have to press the stimulus that has the same colour as the target. The target colour will change as the task progresses, and the frequency that the target colour can be set in the config file.  
The overall amount of time participants spend in this task is set by the length that each target is presented for (`blockTimeLimitms`) multiplied by the number of repetitions (`loopRepetitions`)

## Config

This section lists all of the config options available to change and what they do. These do no have default values, so will need to be set to something for the experiment to work.
For more general information about config files (e.g. their structure) see the
[[General Config Info page|General-Config-info]].

### `run`

Flag to include/exclude task from overall experiment

### `practice`

Flag to include/exclude practice trials (not currently used)

### `allColours`

An array of potential colours for the stimuli.  
See [[Specifying Colours page|Specifying-colours]] for more details about how to define this config parameter.

### `allPositions`

An array of potential positions for the stimuli.

### `startingStimN`

Integer specifying how many stimuli are presented on screen.

### `blockTimeLimitMs`

Integer specifying the length of a 'block' in ms. A block is a run of trials with the same target colour.

### `maxTrialLengthMs`

Integer specifying the max length of a trial in ms. This is effectivly how long a trial wil persist before moving to the next trial. Although (depending on the stimuli settings below) it may be that all the stimuli will have disappeared before the trial ends.

### `startTimeRangeMs`

Array of integers that specify when a stimuli could appear during a trial. The first value is the lower bound and the second is the upper bound. e.g. if set to `[500, 1000]` then each stimuli will appear somewhere between 500ms and 1000ms.

### `durationRangeMs`

Array of integers that specify how long a stimuli could appear during a trial. The first value is the lower bound and the second is the upper bound. e.g. if set to `[1500, 3000]` then each stimuli will appear for between 1500ms and 3000ms.  
If the upper bound of this parameter plus the upper bound of `startTimeRangeMs` is greter than the `maxTrialLength` parameter then it is likely that some trials will end beofre all of the stimuli have disappeared.

### `stimulusDims`

Array of integers specifying the dimensions of the stimuli image (mask) in pixels `[w, h]`

### `rectDims`

Array of integers specifying the dimensions of the stimuli rectangle (colour) in pixels `[w, h]`

### `squareDims`

Array of integers specifying the dimensions of the bounding box that contians each stimuli in pixels `[w, h]`

### `posJitterRange`

Array of integers specifying the range of jitter for the stimuli. The first value is the lower bound and the second is the upper bound. e.g. if set to `[-25, 25]` then each stimuli will be somewhere between -25 and 25 pixels from the centre of the bounding box. This value specifies the jitter range for both the x and y axes, but will generate independent values for each.  

### `loopRepetitions`

The number of repetitions of the blocks, i.e. the number of target colours. E.g. if this value is set to 5 then there will be 5 repetitions and 5 target colours. NB there is no guarantee that all of the target colours will be different.  
The number of `loopRepetitions` multiplied by the `blockTimeLimitMs` will give a good approximation of how long this task will last.

### `stimImgs`

An array of strings, specifying the stimuli images (in this case a bird tempate with a transparent centre that will be filled by the colour of the square drawn underneath).  
Can be left empty to 'switch-off' the stimuli images, leaving just the coloured squares.

### `highScore`

Integer defining the high-score that will be displayed on screen during the task.

## Data

Data for task 3 are recorded in rows with `Screen` == array and `Task` == 3.
THe only column of interest is the accuracy [-1: incorrect, 0: miss, 1: correct]