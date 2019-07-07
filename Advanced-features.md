# Blocks

If you want to divide your questionnaires into two or more parts, you can use blocks. You will find this option under "Advanced settings". Enabling blocks will allow to specify for each item individually in which questionnaire part it should appear. Blocks can for example be useful if you want to divide your experiment into a training phase and a critical phase, or if you want to add a series of example items at the beginning of the questionnaire.

## Setting block per experiment

When blocks are enabled and you create an experiment, you will be able to set a block for all its items. For example, if you want to present a training phase at the beginning of your questionnaire, and then the rest of the materials, you should set the block number to 1 for the "training phase" experiment and to 2 for all other experiments.

## Setting block per item

Instead of assigning a block to an entire experiment, you can also do that for individual items. When adding items manually to an experiment, you can specify the block to which the item belongs. When uploading items via a CSV file, the file can include a column in which the block number is specified for each item. 

## Special case: examples

It is often useful to include a number of examples at the beginning of the experiment to illustrate the task. When blocks are enabled and you create an experiment, you will have the option to mark it as "examples". Its items will then automatically be assigned to block -1 and will precede all other materials.

## Block randomization and block instructions

When blocks are enabled and you generate questionnaires, you can adjust the randomization setting for each block individually. You will also be able to add block instructions that will be presented at the beginning of each block.

# Custom item lists and questionnaires

Instead of using a Latin Square Design or presenting all items to all participants, you can also specify your own distribution across lists. To do this, use the "Upload custom CSV" function instead of "Generate lists". The same option exists for uploading custom questionnaire lists instead of generating them.

# Randomizing question order

If you specify multiple questions for your study, they will always be presented in the same order by default. If you want to randomize presentation order, you will find this option under "Advanced settings". More specifically, presentation order will not be fully random, but it will be ensured that each possible order will occur the same number of times (to extent this is possible, depending on number of questions and stimuli).