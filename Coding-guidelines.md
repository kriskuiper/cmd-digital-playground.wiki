Some coding and/or collaboration guidelines to adhere to.

# Project board
We make use of a project board (trello, kanban, etc) to keep track of our sprints and to-do's so we won't lose sight of our current goals.

![screen shot of the current github project board](https://paper-attachments.dropbox.com/s_7D7C52289C46916C9E50270D9DD03D770FADE5580F7FBD19A863AD0AA4CFAB8A_1593617375308_Screenshot+2020-07-01+at+17.29.31.png)

# Issues
Issues are basically our to-do's for this project.   
If something needs to be done (feature added, bug fixed, refactoring, etc), you 'open an issue' for this.
Go to [issues](https://github.com/kriskuiper/cmd-digital-playground/issues), press 'new issue' and briefly describe the to-do in the title first.

We've got a template for issues, when you try to open an issue you will also see this template by default.

```
## Title (describe the to-do)

## Description
*Replace this paragraph with a brief description of the issue. What is there to be done?*

## Acceptance criteria
*Replace this paragraph with a list of acceptance criteria (what is the 'definition of done?')*

```

# Pull Requests
We've got a template for PR's, whenever you open a PR you will also see this template by default.

```
## Description
*Replace this paragraph with a description of what your PR does. It should describe what functionality you added and how that affects the project.*

## Testing
*Replace this paragraph with a description of how a reviewer can test the functionality or bug fix you added to the project.*

## To do after merging this PR (optional)
*If something has to be done after merging this PR, than you can describe it here.*

```

# Branches
For features, do feat/
for readme, do docs/

# Commits
https://gist.github.com/brianclements/841ea7bffdb01346392c


# 👍🏽 Best practices
- Work in branches, even if it's a one-man project. It helps staying focused on one feature until it's finished, and keeps your from doing 10 different things at the same time. Saves you merge conflicts, too. In this project you can only collaborate via Pull Requests anyways, so branches are mandatory.
- ^ also helps with 'closing' a feature, so you are more likely to move on to the next. Too little time, too much ideas.
- Commit early, commit often.
- Make single-purpose commits, following our commit guidelines
- Always fix your .gitignore-contents asap; node_modules or the like won't ever be pushed that way.
- Styling comes last. It's gonna change anyways so most of the time, it's better to fix the technical stuff first.
- Don't use declarations in the global scope.
- Start your project with writing down the future function names (pre-actors, basically).
- Google, google, google. 99% of the time, it'll get you to the solution of your problem.
- Set timers for solving problems that aren't super relevant in the current sprint but you do would like to work on; 25 mins tops, otherwise you'll be stuck with this for too long.
- Make an actor diagram halfway through, it's a great reminder to refactor the code.
- Explicitly limit the scope of your functions
- Remember that most problems/features that have to do with the UI, can be fixed with mainly CSS.
- Do not use .innerHTML
- If there's an error, walk through your code from the top/beginning; explain it to your rubber ducky and state where certain data is passed.
- Implement useful error handling.