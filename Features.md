### Discovering duplicate Feature titles.

There should be no reason to have the exact same Feature titles spanning across various feature files. It is best to keep the feature files cohesive and collect the relevant scenarios in a single feature file.

### Discovering duplicate Scenario descriptions.

Scenario descriptions should also be unique. Using a scenario outline to group together repetitive steps is advisable. Otherwise, scenarios should remain cohesive.
 
### Discovering duplicate Steps.

### Provide QuickFix for 'Given' steps that have been repeated across all of the scenarios and migrate them into the 'Background'.

### Provide QuickFix for consecutive Given/When/Then steps and refactor them into 'And' or 'But' steps.

### Format Cucumber tests as soon as they are saved (or through CTRL-SHIFT-F).

### Cucumber grammar/syntax validation -- Before writing neat tests, they have to be valid beforehand!

### Outline view of Cucumber tests.