# Troubleshooting

## The CSV upload does not work.

If the CSV upload of items, lists, or questionnairs does not work, check the following:

* Make sure that your file adheres to CSV format, i.e., you consistently use the same column delimiter throughout the file (colon, semicolon, comma, space, or tab) and that there is the same number of cells in each line, e.g.:  
  
  item;condition;content  
  1;a;Peter likes Mary.  
  1;b;Peter Mary likes.  
  2;a;John likes Sue.  
  2;b;John Sue likes.

* If you have an additional column, e.g., for item-specific questions, make sure that the cell is present in all lines, even if you want to change the default question only in a few cases:  
  
  item;condition;content;question  
  1;a;Peter likes Mary.;How acceptable is this sentence?  
  1;b;Peter Mary likes.;How acceptable is this sentence?  
  1;c;Likes Peter Mary.;How acceptable is this sentence?  
  1;d;Does Peter like Mary?;How acceptable is this question?

* If a cell contains the delimiter character or a line break, make sure it is enclosed by quotation marks, e.g.:  
  
  item;condition;content  
  1;a;"Peter likes Mary; and he like Sue, too."  
  1;b;"Does Peter like Mary?  
  Yes, and he likes Sue, too."

* When creating your CSV file with LibreOffice Calc, there is the option to automatically out quotation marks around all cells containing text: "Save as... CSV" --> check the box "Edit filter settings" --> check the box "Quote all text cells". See also the [LibreOffice Wiki](https://help.libreoffice.org/3.5/Common/Export_text_files). This helps to avoid potential problems with delimiters and line breaks.

* If you create your CSV file with LibreOffice or a similar spreadsheet software, it is recommended to check with a text editor whether the file was saved as intended and everything looks as described above.

If the upload still fails, you can send us an e-mail with the CSV file so that we can check what goes wrong.

## There is something I cannot edit.

What you can edit depends on the status (draft / published / finished) and what parts of the study have already been created, e.g., whether questionnaires were already generated and whether there are already results. In most cases, if something is deactivated in one of the edit forms, you will see a message telling you what you would need to do to change it (e.g., set the study status to draft and delete the questionnaires).

For example, once you generate questionnaires, you will not be able to change any settings that have to do with blocks.

Once you collect results, the editing options will be highly limited. You will not be able to edit...
* questions
* materials
* questionnaires
* most study settings

This is because these changes would potentially make the structure of newly created results incompatible with the ones that already have been saved and thus invalidate the result file. To solve this...
* download the current results and save them on your computer
* delete all trials in L-Rex
* make the required changes to the study
* continue collecting results (note that when you then download the results again, the file will only contain the new results collected after the change to the study was made)