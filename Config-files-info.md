## Outline

User editable options for each experiment can be found in that experiment's config file.  
All config files can be found in the `config/` directory (e.g. `config/expt1_config.js`.  
These can be edited in most simple text editors (e.g. notepad) or using the GitLab WebIDE.

## General structure

All of the config files follow the same structure:
- The name of the top-level variable the configuration will be exported as (e.g. `var expt1_config`).
- Individual items contained within curly brackets `{}`, each seperated by a comma.

```javascript
var expt1_config = {
    fixationDuration: 250,
    fixationPostTrial: 0, 
    ... ,
    staircaseDown: 1,
}
```
## Adjusting values in the config file

Only the values for each item should be changed (e.g. the `250` in `fixationDuration: 250`), changing anything else (e.g. the names of the items, the name of the variable, etc.) will likely result in issues running the experiment.

