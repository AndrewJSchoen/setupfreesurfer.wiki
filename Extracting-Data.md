After all data has been processed, you will want to extract all the data for the subjects.
To run this command, you will need to assemble a text file containing all the subjects you want to extract data from. It can either be all in one line, or one subject per line. If running a non-longitudinal study, the "subject IDs" will simply be as originally designed, e.g. 001. If running a longitudinal study, the "subject IDs" will be of the form "001_1.long.001_base".

## Extract Data:
Suppose you place that file at `/path/to/directory/subjects/subjectlist.txt`. 

`/path/to/directory/scripts/Extract.sh --subjectlist /path/to/directory/subjects/subjectlist.txt`