# Step-by-step guide: how to create a rating experiment

Setting up a rating experiment with L-Rex consists of the following steps:

![Steps for creating a study in L-Rex](https://raw.githubusercontent.com/2e2a/l-rex/master/doc/lrex-steps.png)

## 1. Create a study

A "study", in L-Rex's terms, is a set of experiments that you want to run together. The materials of all experiments belonging to a study will be presented to the participants within a single questionnaire.

Example to clarify what we mean by "study": _You have two hypotheses. You create two independent experimental designs with 20 items each to test the hypotheses. You want to mix the two item sets and present them within a single questionnaire. In L-Rex's terms, the two experiments form a single "study"._

When you create a study, you can set the following properties:
* The title of the study.
* The item type: Your items can either be (i) plain text, (ii) rich text with mark down (allowing for special formatting like italics or boldface) or (iii) audio files. If you want to use audio files, you have to host them somewhere yourself (audio file hosting is not provided by L-Rex).
* Password: You can set a password for your study. The participants will need to enter the password to access the questionnaire.
* ID: Enable this option if you want your participants to enter some means of identification at the beginning of the experiment (e.g., a number, a code, a name).
* End date: You can set a final date for participation. After that date, the study will no longer be available to the participants.
* Maximal number of participants: You can set a limit for participants. After that number of participants has completed the study, it will no longer be available.


## 2. Add questions and task instructions

After creating the study, set one or more questions that will be displayed along with each stimulus. For each question, you can set the following properties:
* Question: The question text that will be displayed, e.g. "How acceptable is this sentence?" or "Is this grammatical?"
* Scale labels: The answer options that your participants can select in response to the question. They have to be separated by commas, e.g. "1,2,3,4,5" or "yes,no".
* Legend (optional): This text will be displayed under the rating scale of each stimulus. It should be a brief reminder for the participant how they should interpret the rating scale.
Click on "Submit" to save a question and "Add" to provide another question.

By default, the same question texts, scale labels, and legends will be displayed for all items in your study. The default can be overwritten for individual items; see [section on adding items](https://github.com/2e2a/l-rex/wiki/Guide#4-add-items) for details.

You will also have to specify the task instructions: explain to your participants what they have to do in your study. The instructions will be presented to participants on the first page of the questionnaire. You also need to provide an outro text, which will be presented on the last page of the questionnaire. For both texts, you can optinally use [Markdown](https://en.wikipedia.org/wiki/Markdown#Example) to create rich text.


## 3. Create an experiment

An "experiment", in L-Rex's terms, is a set of items with a consistent number of conditions.

Example to clarify what we mean by "experiment": _You have created 20 items, each in four conditions, for your word order hypothesis; and you have created 20 items, each in two conditions, for your case hypothesis. These are two "experiments". You might additionally want to include fillers/distractors that do not have a systematic design. In L-Rex's terms, the additional fillers would count as a third "experiment" with one condition per item._

You can create one or more experiments within a study. You need to set a title for each experiment.

### Special types of experiments

There are two special types of experiment: 
* Fillers: When creating a filler/distractor experiment, you can mark it as such. This setting will be relevant if you want to pseudo-randomize the questionnaires.
* Examples: You might want to present some special items to illustrate the task at the beginning of the experiment. To enable the "example" experiment type, you will need to use [blocks (advanced feature)](https://github.com/2e2a/l-rex/wiki/Advanced-features#blocks).

## 4. Add items

### Adding text items manually

If you want to use text items, you can type them in manually. To facilitate this, you can use the "pregenerate items" function. It will create empty text fields for the amount of items and conditions that you need. If you want to adjust the question(s) or rating scale for individual items, use "Customize questions".

### Adding links to audio items manually

Make sure that your audio files are uploaded to a web space of your choice and publically available. 

You can include them in the experiment by adding a link to each audio file. If you want to add them manually, you can use the "Pregenerate items" function. It will create empty fext fields for the amount of items and conditions that you need, and you can copy the corresponding links to the text fields. If you want to adjust the question(s) or rating scale for individual items, use "Customize questions".

### Adding text/audio items by uploading a CSV file.

As an alternative to adding the items manually, you can upload a file containing the texts/links. Your CSV file needs to contain at least the following columns: item number, condition, and content (either a text or a link to an audio file). The following characters can be used as column delimiters: colon, semicolon, comma, space, or tab.

Example of what the CSV file should look like (with ; as delimiter):

    item;condition;text  
    1;a;Peter likes Mary.  
    1;b;Peter Mary likes.  
    2;a;John likes Sue.  
    2;b;John Sue likes.

In addition, you can optionally provide individual questions, scale labels, and legends for each item by adding further columns.

### Validating the items

After adding items manually, they need to be validated for consistency. Click on "Validate", and L-Rex will check whether there is no gap in the item numbering, and whether each item is available in the same number of conditions. After uploading items via a CSV file, validation will take place automatically.

## 5. Create lists

The next step after adding and validating the items is to distribute them across lists. There are two options:
* The items can be distributed according to a Latin Square Design, i.e. in such a way that each participant will see each item in exactly one of the conditions, 
* Or you can choose to present all items in all conditions to each participant.

This is done for each experiment individually.

After this step is completed, you can go back to step 3 and add another experiment to your study. When all experiments are complete, you can proceed to step 6 and create the questionnaires.

## 6. Create questionnaires

A "questionnaire", in L-Rex's term, is the ordered list of stimuli that an individual participant will see. The questionnaires will be generated automatically when you click on "Generate questionnaires". You can choose between three options:
* Pseudo-randomization: L-Rex will attempt to order the items in such a way that (i) two items of the same experiment do not follow each other directly (with the exception of experiments marked as fillers), and (ii) after an item of experiment E in condition C was presented, the next item of experiment E that the participant will see will not be in condition C.
* Randomization: the order of items will be fully random.
* You can also create questionnaires without any randomization. In that case, the items will be presented sequentially according to their item number.

## 7. Test and publish the study

When the questionnaires are ready, you can test the study using the "Test link" in the "Status" box. Test trials will be saved, but not included in the final result files for download.

After testing, you can publish the study and make the link available to your participants. Go to the main view of your study an click on "Publish" below the study title. Now it will be publically available and you will find a "Participant link" in the "Status" box. Send this link to your participants (along with the password, if you set one).

## 8. View/download the results

You can view and/or download the results at any point once at least one participant completed their questionnaire. 

The summarized results can be aggregated by subject, item, or both. There is also the option to download the complete (non-aggregated) result table as a CSV file.

In the list of individual results, you will also find information about the participation time, the questionnaire version that was presented to each participant, and the questionnaire status (created = the participant has started the questionnaire but has not provided any rating yet; started = the participant has provided at least one rating; finished = the participant has completed the questionnaire; abandoned = the participant provided at least one rating but was inactive for more than an hour).