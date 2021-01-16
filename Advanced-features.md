# 1. Blocks

If you want to divide your questionnaires into two or more parts, you can use blocks. You will find this option under "Advanced settings". Enabling blocks will allow to specify for each item individually in which questionnaire part it should appear. Blocks can for example be useful if you want to divide your study into a training phase and a critical phase, or if you want to add a series of example items at the beginning of the questionnaire.

## Setting block per set of materials

When blocks are enabled and you create a set of materials, you will be able to set a block for all its items. For example, if you want to present a training phase at the beginning of your questionnaire, and then the rest of the materials, you should set the block number to 1 for the "training phase" set and to 2 for all other sets of materials.

## Setting block per item

Instead of assigning a block to an entire set of materials, you can also do that for individual items. When adding items manually, you can specify the block to which the item belongs. When uploading items via a CSV file, the file can include a column in which the block number is specified for each item. 

## Special case: examples

It is often useful to include a number of examples at the beginning of the study to illustrate the task. When blocks are enabled and you create a set of materials, you will have the option to mark it as "examples". Its items will then automatically be assigned to block "-1" and will precede all other materials.

## Block randomization and block instructions

When blocks are enabled and you generate questionnaires, you can adjust the randomization setting for each block individually. You will also be able to add block instructions that will be presented at the beginning of each block.

# 2. Custom item lists and questionnaires

Instead of using a Latin Square Design or presenting all items to all participants, you can also specify your own distribution across lists. To do this, use the "Upload custom CSV" function instead of "Generate lists". The CSV file should have a column specifying the list number (sequential, starting with 0) and a column containing the list of items (separated by commas), e.g.:

    list;items  
    0;1b,2c,3d,4a  
    1;1c,2d,3a,4b
    2;1d,2a,3b,4c  
    3;1a,2b,3c,4d

The same option exists for uploading custom questionnaire lists instead of generating them. The CSV file should have a column specifiyng the questionnaire number (sequential, starting with 0) and a column containing the list of stimuli. The latter should be a comma-separated list of strings of the following form: MATERIALS-Nx (MATERIALS = name of materials set, N = item number, x = condition identifier), e.g.:
  
  questionnaire;stimuli
  0;examples-1a,fillers-1a,items-2b,items-1a,fillers-2a
  1;examples-1a,items-2a,fillers-1a,items-1b,fillers-2a

# 3. Randomizing question order

If you specify multiple questions for your study, they will always be presented in the same order by default. If you want to randomize presentation order, you will find this option under "Advanced settings". More specifically, presentation order will not be fully random, but it will be ensured that each possible order will occur the same number of times (to the extent this is possible, depending on number of questions and stimuli).

# 4. Feedback (beta)

Note: this is the latest feature that has been added, please contact us if you encounter errors.

Sometimes it can be useful to give the participants feedback (e.g. during an example or training phase at the beginning of the study, to make sure that the task was understood as intended). You can enable the feedback feature in the "Advanced options". Then, you will be able to set a text per item that will be shown when the participant chooses a specific rating. When that happens, the participant will not proceed to the next page upon submitting the rating, but will stay on the same page, and the message "Please note the following feedback" (text can be customized in the study settings) will be displayed. The participant then gets the chance to change the rating and will be able to proceed to the next page.