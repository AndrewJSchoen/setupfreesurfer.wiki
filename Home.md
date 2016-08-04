# Setupfreesurfer Wiki!

FreeSurfer is fairly easy to initiate, but there are lots of different types of edits that can be done within the pipeline, and no out-of-the-box way of tracking them. Setup FreeSurfer attempts to standardize all these things, creating standard scripts for running reprocessing commands, viewing commands, and tracking with a web-based spreadsheet.


### Example (View "Cross" subject, Longitudinal, for CP Edits):
`/path/to/directory/scripts/View.sh --subject 001 --timepoint 1 --phase cross --type cp`
### Example (View "Base" subject, _Always Longitudinal_, for Tal Edits):
`/path/to/directory/scripts/View.sh --subject 001 --timepoint 1 --timepoint 2 --phase base --type tal`
### Example (View "Long" subject, _Always Longitudinal_, for WM Edits):
`/path/to/directory/scripts/View.sh --subject 001 --timepoint 1 --phase long --type wm`

***

### Example (Extract all data):
Create a text file with a list of all subjects you want to extract data from. It can either be all in one line, or one subject per line. Suppose you place that file at `/path/to/directory/subjects/subjectlist.txt`
`/path/to/directory/scripts/Extract.sh --subjectlist /path/to/directory/subjects/subjectlist.txt`