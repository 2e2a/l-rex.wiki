# Step-by-step guide: how to create a rating experiment

Creating and running a study in L-Rex is divided into three main phases: **draft / published / finished**.

When you create a new study, it will have **draft** status at first. In the drafting phase, you set up your study, which consists of the following main steps:
* Setting the task, instructions, and general study options
* Adding materials
* Generating questionnaires

You will find more information on the individual steps below in this Wiki. You will also find suggestions for required and optional steps on the dashboard of your study.

After setting up and testing your study, you can set its status from draft to **published**. Now it will be publically available and you can send out the link and collect results from participants.

When you have collected the desired amount of data, you can set the study status to **finished**. It will not be publically available anymore and you can download everything you need. The final step is archiving the study. (Note: the archiving feature is not fully implemented yet, there might be errors when archiving, copying, and restoring studies.)

You can always go back to a prior phase if you need to adjust something. Depending on the progress of your study, this can require interim saving and removing of the current results (prompted by a warning) to avoid creating inconsistencies by post-hoc changes.

## 1. Create a study

When you create a study, you have to set the following properties:
* The title of the study.
* The item type: Your items can either be (i) plain text, (ii) rich text with [Markdown](https://en.wikipedia.org/wiki/Markdown#Example) (allowing for special formatting like italics or boldface) or (iii) audio files. If you want to use audio files, you have to host them somewhere yourself (audio file hosting is not provided by L-Rex).

Additionally, you can also use the following optional settings restricting participation:
* Password: You can set a password for your study. The participants will need to enter the password to access the questionnaire.
* ID: For fully anonymous participation, choose the option "no participant IDs" (default). If you want participants to enter an ID that they receive independently (e.g., a number/code/name from an external participant recruitment platform) at the beginning of the questionnaire, choose the option "Participants are asked to enter an ID". The third option is to have L-Rex automatically generate a unique identifier (code) for each participant. It will be displayed at the end of the questionnaire and can be used e.g. as proof of participation.
* End date: You can set a final date for participation. After that date, the study will no longer be available to the participants.
* Maximal number of participants: You can set a limit for participants. After that number of participants has completed the study, it will no longer be available.


## 2. Add questions and task instructions

After creating the study, set one or more questions that will be displayed along with each stimulus. For each question, you can set the following properties:
* Question: The question text that will be displayed, e.g. "How acceptable is this sentence?" or "Is this grammatical?"
* Scale labels: The answer options that your participants can select in response to the question. They have to be separated by commas, e.g. "1,2,3,4,5" or "yes,no" (without spaces after the commas – if you add a space character, it will be part of the following label).
You can choose to randomize the order in which the scale values are presented (not recommended for standard scales, but can sometimes be useful for certain types of forced-choice questions).
* Legend (optional): This text will be displayed under the rating scale of each stimulus. It should be a brief reminder for the participant how they should interpret the rating scale (e.g., "1 = bad, 5 = good").

If you want to define more than one question: After submitting/saving a question, an additional empty form will automatically appear which you can use to add the next question.

By default, the same question texts, scale labels, and legends will be displayed for all items in your study. The default can be overwritten for individual items; see [section on adding items](https://github.com/2e2a/l-rex/wiki/Guide#4-add-items) for details.

You will also have to specify the task instructions: explain to your participants what they have to do in your study. The instructions will be presented to participants before they start the questionnaire. You also need to provide an intro and outro text, which will be presented on the first/last page of the questionnaire. For both texts, you can optionally use [Markdown](https://en.wikipedia.org/wiki/Markdown#Example) to create rich text (allowing for special formatting like italics or boldface).

You can also add one or more demographic questions (e.g., for age, native language(s), etc.); see section [8](https://github.com/2e2a/l-rex/wiki/Guide#8-viewdownload-the-results) for further information on how demographic data is handled in L-Rex.


## 3. Create materials

You can add one or more sets of materials to your study (e.g., a set of critical items and a set of fillers/distractors). Each set needs to be consistent with respect the number of items and conditions: within a set of materials, every item needs to be present in the same number of conditions (e.g., valid: "1a, 1b, 2a, 2b"; invalid: "1a, 2a, 2b"). 

When creating a set of materials, you have to decide how they will be distributed among participants. There are two options:
* The items can be distributed according to a Latin Square Design, i.e. in such a way that each participant will see each item in exactly one of the conditions, 
* or you can choose to present all items in all conditions to each participant.

You can decide this for each set of materials individually.

### Special types of material sets

There are two special types of material sets: 
* Fillers: When creating a set of filler/distractor materials, you can mark them as such. This setting will be relevant if you want to pseudo-randomize the questionnaires.
* Examples: You might want to present some special stimuli to illustrate the task at the beginning of the experiment, preceding all other materials. To enable the "example" experiment type, you will need to use [blocks (advanced feature)](https://github.com/2e2a/l-rex/wiki/Advanced-features#blocks).

## 4. Add items

### General restrictions

Items need to be numbered consecutively, starting with 1.  
Condition labels can be any string (maximal length: 8) of characters and/or numbers (e.g., "a", "b", "c" / "cond1", "cond2", "cond3" etc.).

### Adding text items manually

If you want to use text items, you can type them in manually. To facilitate this, you can use the "pregenerate items" function. It will create empty text fields for the amount of items and conditions that you need. If you want to adjust the question(s) or rating scale for individual items, use "Customize questions".

### Adding links to audio items manually

Make sure that your audio files are uploaded to a web space of your choice and publically available. 

You can include them in the experiment by adding a link to each audio file. If you want to add them manually, you can use the "Pregenerate items" function. It will create empty fext fields for the amount of items and conditions that you need, and you can copy the corresponding links to the text fields. If you want to adjust the question(s) or rating scale for individual items, use "Customize questions".

It is possible to have more than one audio link per item. In this case, enter the URLs separated by commas.

Additionally, you can also provide a description for each audio item (optional), which will be presented above the audio file(s). You can use [Markdown](https://en.wikipedia.org/wiki/Markdown#Example) for special formatting.

### Adding text/audio items by uploading a CSV file

As an alternative to adding the items manually, you can upload a file containing the texts/links. Your CSV file needs to contain at least the following columns: item number, condition, and content (either a text or a link to an audio file). The following characters can be used as column delimiters: colon, semicolon, comma, space, or tab. Cells containing strings (condition, content) can optionally be enclosed by quotation marks (if you use LibreOffice/OpenOffice Calc to make your file, the quotation marks can be added automatically when saving as csv). If the content cell contains the delimiter symbol or linebreaks, enclosing it by quotation marks is obligatory.

Example of what the CSV file should look like (with ; as delimiter):

    item;condition;content  
    1;a;Peter likes Mary.  
    1;b;Peter Mary likes.  
    2;a;John likes Sue.  
    2;b;John Sue likes.

In addition, you can optionally provide individual questions, scale labels, and legends for each item by adding further columns. For audio items, you can also provide a column for the description. If you are using any of the optional columns, enclose the strings in them by quotation marks, too.

## 5. Validate the items and create lists

After adding items manually, they need to be validated for consistency. Click on "Validate / create lists". L-Rex will check the following:
* whether there is no gap in the numbering of the items
* whether all items are available in the same conditions
* whether any of the stimuli are identical (which can be intended, this is just a warning in case an item was duplicated by accident)

Then, lists will be created according to your setting for the set of materials (Latin-Square Design or presenting all conditions to all participants). Check whether the lists were created correctly.

After uploading items via a CSV file, validation and creation of lists will take place automatically.

After this step is completed, you can go back to step 3 and add another set of materials to your study. When all materials are complete, you can proceed to step 6 and create the questionnaires.

## 6. Create questionnaires

A questionnaire is the ordered list of stimuli that an individual participant will see. The questionnaires will be generated automatically when you click on "Generate questionnaires". You can choose between three options:
* Pseudo-randomization: L-Rex will attempt to order the items in such a way that (i) two items of the same experiment do not follow each other directly (with the exception of experiments marked as fillers), and (ii) after an item of experiment E in condition C was presented, the next item of experiment E that the participant will see will not be in condition C.
* Randomization: the order of items will be fully random.
* You can also create questionnaires without any randomization. In that case, the items will be presented sequentially according to their item number.

If you choose pseudo-randomization or randomization, L-Rex will generate four (pseudo-)randomized permutations per questionnaire version required by the design. For example, three conditions distributed in a Latin square design will require three questionnaire versions, and thus a total of 12 questionnaires will be generated (4x3 = 12).

## 7. Add contact information and consent form

You need to provide your name and e-mail address. This information will be displayed during participation in case someone encounters a problem or has questions about the study.

You also need to provide a consent form. It will be shown before the study begins. Participants will only be able to access the questionnaire after agreeing to this form. The form should inform participants about the purpose of the study, any special conditions or risks of participation, and how their data will be processed and saved. 

## 8. Test and publish the study

When the questionnaires are ready, you can test the study using the "link for testing" on the dashboard. Test trials will be saved, but not included in the final result files for download, but they will be listed individually in the "Trials" view. It is recommended to check here whether all information is stored correctly before publishing the study. During test trials, you can jump to later parts of the questionnaire by adjusting the number in the URL (this is disabled in real trials).

After testing, you can set the study status to "published" on the dashboard page. Now it will be publically available and you will find a "link for participants" on the dashboard. Send this link to your participants (along with the password, if you set one). While the study is in "published" mode, editing it is limited. To make changes to your study, set the status to "draft" again. For some changes, it is also necessary to save and delete the results first (this is to make sure that a single result file never accidentally lumps together data obtained by different methods).

## 9. View/download the results

You can view and/or download the results at any point once at least one participant completed their questionnaire. 

The summarized results are always shown aggregated by condition, and they can additionally be aggregated by participant or item. You can also download the complete (non-aggregated) result table as a CSV file.

In the list of individual results, you will also find information about the participation time and duration, the questionnaire version that was presented to each participant, and the questionnaire status (how many of the questions are already answered).

The data in the result file is anonymous. Participant-related data can be downloaded it a separate file. It contains demographic data (if demographic questions were included), the mapping between participant numbers and IDs (if IDs were used), and participation times (when the trial started/ended and how long it took). To make sure that no personalized data is stored unnecessarily, delete the file with the participant-related data when it is not needed anymore.

After collecting the data, set the study status to "finished". Now it will not be publically available anymore. A finished study can be archived: in the process of archiving, you will download a set of files containing the study settings, materials, and results for your records, and the study will be deleted from the server. You can re-create a study in L-Rex from a saved archive file. (Note: the archiving feature is not fully implemented yet, there might be errors when archiving, copying, and restoring studies.)