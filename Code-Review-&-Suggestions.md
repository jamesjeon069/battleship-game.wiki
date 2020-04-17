### CODE DOCUMENTATION
Overall, most of the source files contain detailed elaboration on what each part of the codes do. This is helpful as it provides better understanding to those who first read the codes and were trying to understand the logic of the program flow. Though, some of them were inconsistently documented and these (currently) include:
* GameResources.vb
* UtilityFunctions.vb
* GameController.vb
* Ship.vb
* Player.vb

It would be good if these flaws could be improved by adding explanations to whichever part that requires further elaboration.

### WHAT TO DO AFTER CONVERSION OF CODE
During the initial code review, it is founded that some of the source files contained a few lines of code that has been commented. These files are:
* DeploymentController.vb
* MenuController.vb
* GameResources.vb
* GameController.vb

This might be part of the reason that the current program is only partially functional. Therefore, as soon as the whole code base is converted from Visual Basic to C#, these lines of code should be fixed accordingly in order to test the actual functionality of the program. Then, the program is to be fixed according to the issues listed in the TODO, BUG or FIXME page.