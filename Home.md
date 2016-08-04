# Setupfreesurfer Wiki!
## Setup
Running the script with the `-h` option will output a help page, which lists the information below.
### Usage:
`setupfreesurfer.py [options] (--data_dir <dir> | -d <dir>) (--code_dir <dir> | -c <dir>) [(--freesurfer_home <dir> | -f <dir>)] [--host <host>]`
### Example (Non-Longitudinal Study, freesurfer home specified, no host specified):
`setupfreesurfer.py --data_dir /path/to/directory --code_dir /path/to/directory --freesurfer_home /apps/x86_64_sci7/freesurfer-latest`
### Example (Longitudinal Study, no freesurfer home specified, current host specified):
`setupfreesurfer.py -l -d /path/to/directory -c /path/to/directory --host current`

## Running Scripts
Setupfreesurfer will create a number of scripts, which call standardized scripts. You will execute your own scripts from the directories you create. 
### Example (Initialize "Cross" subject, Longitudinal, two scans):
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --timepoint 1 --inputfile /path/to/image1.nii.gz --inputfile /path/to/image2.nii.gz`
### Example (Initialize "Cross" subject, Non-Longitudinal, one scan):
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --inputfile /path/to/image1.nii.gz`
### Example (Rerun "Cross" subject with WM Edits, Longitudinal):
`/path/to/directory/scripts/Cross_wmRerun.sh --subject 001 --timepoint 1`
### Example (Initialize "Base" subject, _Always Longitudinal_):
`/path/to/directory/scripts/Base_Initialize.sh --subject 001 --timepoint 1 --timepoint 2`
### Example (Rerun "Base" subject with CP Edits, _Always Longitudinal_):
`/path/to/directory/scripts/Base_cpRerun.sh --subject 001 --timepoint 1 --timepoint 2`
### Example (Initialize "Long" subject, _Always Longitudinal_):
`/path/to/directory/scripts/Long_Initialize.sh --subject 001 --timepoint 1`

***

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