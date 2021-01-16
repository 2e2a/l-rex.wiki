# Troubleshooting

## The CSV upload does not work.

If the CSV upload of items, lists, or questionnairs does not work, check the following:

* Make sure that your file adheres to CSV format, i.e., you consistently use the same column delimiter throughout the file (colon, semicolon, comma, space, or tab) and that there is the same number of columns in each line, e.g.:
  item;condition;content  
  1;"a";"Peter likes Mary."  
  1;"b";"Peter Mary likes."  
  2;"a";"John likes Sue."  
  2;"b";"John Sue likes."
* If a cell contains the delimiter character or a line break, make sure it is enclosed by quotation marks, e.g.:
  item;condition;content  
  1;"a";"Peter likes Mary; and he like Sue, too."  
  1;"b";"Does Peter like Mary?
  Yes, and he likes Sue, too."

If the upload still fails, you can send us an e-mail with the CSV file so that we can check what goes wrong.


## There is something I cannot edit.

...