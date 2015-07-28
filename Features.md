### Discovering duplicate Feature titles.

There should be no reason to have the exact same Feature titles spanning across various feature files. It is best to keep the feature files cohesive and collect the relevant scenarios in a single feature file.

### Discovering duplicate Scenario descriptions.

Scenario descriptions should also be unique. Using a scenario outline to group together repetitive steps is advisable. Otherwise, scenarios should remain cohesive.
 
### Discovering duplicate Steps.

It is not necessary to have the exact same steps within a particular scenario. If they exists, the user should think about altering their statements such that a single statement would suffice and cover its intentions.

### Provide QuickFix for 'Given' steps that have been repeated across all of the scenarios and migrate them into the 'Background'.

In Cucumber, 'Given' steps are used to set up the context of a particular scenario. If it is being repeated across all of the scenarios in the feature file, it is best (and also to improve readability & maintainability) to move these steps into the 'Background'.

### Provide QuickFix for consecutive Given/When/Then steps and refactor them into 'And' or 'But' steps.

Although Cucumber does not distinguish between 'Given', 'When', 'Then', 'And', and 'But' steps, it is still advisable for the reader's sake to create a scenario that reads like the English/plain-text language. Utilizing the 'And' and 'But' keywords not only help make it easier to understand the scenario but it also encourages the user to think about the necessity of these steps.

### Cucumber grammar/syntax validation -- Before writing neat tests, they have to be valid beforehand!

Since SEED is founded upon Xtext, Xtext first requires Cucumber in grammar form before any of its features can be implemented. Therefore, Xtext would validate the Cucumber tests against the grammar when they are being written and the user would know ASAP when/if he/she has made a syntax error.

### Outline view of Cucumber tests.

Cucumber tests can get pretty large after some time. To ease the user's navigation/walkthrough of the tests, he/she can view the tests by their outline in Eclipse.

### Preferences.

With the help of Xtext, SEED allows users to customize their Cucumber tests in terms of syntax coloring and test templates. This can be done through the Eclipse "Preferences" option (under "Gherkin")

Cucumber tests can get pretty large after some time. To ease the user's navigation/walkthrough of the tests, he/she can view the tests by their outline in Eclipse.

### Identifying lengthy Scenarios and Scenario Outlines.

It is mentioned on the <a href ="https://cucumber.io/docs/reference#scenario">Cucumber docs</a> that each scenario should keep to 3-5 steps in order to not lose their expressiveness.

This feature includes identifying scenarios that have more than 1 'When' step. Further explanation on why this is recommended can be found on <a href="https://cucumber.io/docs/reference#steps">here</a>.

### Identifying lengthy Background.

It is mentioned on the <a href="https://github.com/cucumber/cucumber/wiki/Background">Cucumber WIKI </a> that the Background should be kept short (i.e. not more than 4 steps) such that irrelevant steps are moved towards the Step Definitions instead.

### Identifying conjunctive steps and provide QuickFix for splitting said steps (into multiple steps).

One of Cucumber's best practices include having each step being responsible for a single thing and not doing anymore than that. If there needs to be an 'and' in the step, it should be split into its own step. This keeps each step short and neat.

### Able to detect if a Scenario(s) has multiple/consecutive 'When' steps and suggest a better solution for it.

According to Cucumber's <a href="https://cucumber.io/docs/reference#steps">reference documentation</a>, it's strongly recommended to only have a single 'When' step per scenario. If you feel compelled to add more, it's usually a sign that you should split the scenario up in multiple scenarios.

### Able to detect if/when multiple Scenarios are similar to one another and provide QuickFix for combining them into a single Scenario Outline.

Copying and pasting scenarios to use different values quickly can become tedious and repetitive. Therefore, Cucumber has provided the Scenario Outline template to counter this annoyance. However, it can get increasingly difficult to keep track of which Scenarios that you have written so far are similar to the ones that you're about to add onto the Cucumber test file. Therefore, SEED will aid the user in such a way that when it detects potential Scenario Outline candidates, it will tell the user AND also provide a QuickFix option for combining them without the user having to manually do it!

More on Scenario Outlines and how two or more Scenarios can be similar can be found on <a href="https://github.com/cucumber/cucumber/wiki/Scenario-Outlines">here</a> and <a href="https://cucumber.io/docs/reference#scenario-outline">here</a>.