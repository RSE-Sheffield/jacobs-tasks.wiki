# Experiment 1 - Coloured squares staircase

## Outline

This task presents participants with an array of stimuli (differently coloured squares), followed by a probe stimulus (a single coloured square). Participants have to indicate whether the probe stimulus appeared in the array.  
The difficulty of the task is adaptive, so that as participants answer correctly the task gets harder (more stimuli in the array), and as they answer incorrectly the task gets easier (fewer stimuli in the array). This uses a staircase approach to adapting the diffculty (i.e. `N` correct/incorrect answers makes the task harder/easier; where `N` is specified in the config file)

## Config

This section lists all of the config options available to change and what they do. These do no have default values, so will need to be set to something for the experiment to work.  
For more general information about config files (e.g. their structure) see the [General Config Info page](../General-Config-info)

### `fixationDuration`
Duration (ms) the fixation screen is displayed for

### `fixationPostTrial`
Duration (ms) of blank screen after the fixation screen

### `stimulusDuration`
Duration (ms) the stimulus is displayed for

### `stimulusPostTrial`
Duration (ms) of blank screen after stimulus

### `nTrialReps`
Number of times the trials should be repeated.  
By default there are two types of trials ('Probe present in array' and 'Probe absent in array'; distrubuted 50:50), so this value should be half of the total number of trials you want to include.

### `stimSize`
Size of the stimulus in pixels

### `stimBord`
Size of the border around each stimulus in pixels
This prevents stimuli from being draw directly next to one another.

### `colours`
An array of potential colours for the stimuli. There should be at least 1 + (the value of the [[maxValue|Experiment-1#maxvalue]] option) stimuli in the array.  
e.g. If `maxValue: 8` then there should be 9 items in the array.

The value for this option should always be placed in square brackets, with each item seperated by a comma. e.g.
```javascript
colours: ["red", "blue", "yellow", "green", "LemonChiffon", "#003333", "hsl(300, 100%, 50%)", "magenta", "rgb(128, 255, 255)"],
```
The values in this array can be specified as any combination of:
 - Colour names (e.g. `"LemonChiffon"`),
 - Hex values (e.g. `"#003333"`),
 - RGB values (e.g. `"rgb(128, 255, 255)"`),
 - HSL values (e.g. `"hsl(300, 100%, 50%)"`)

Named colours are limited to [these 140 names](https://www.w3schools.com/colors/colors_names.asp) but more potential colours can be generated in Hex, RBG, or HSL using a [colour picker](https://www.w3schools.com/colors/colors_picker.asp).


### `startValue`
The starting number of stimuli

### `minValue`
Minimum number of stimuli

### `maxValue`
Maximum number of stimuli

### `staircaseUp`
Number of correct answers to move up the staircase (i.e. increase the diffculty)

### `staircaseDown`
Number of incorrect answers to move down the staircase (i.e. decrease the diffculty)
