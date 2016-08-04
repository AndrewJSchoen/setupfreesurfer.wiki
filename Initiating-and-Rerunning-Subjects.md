Setupfreesurfer will create a number of scripts, which call upon standardized scripts. You will execute your own scripts from the directories you create. 
## Non-Longitudinal

### Cross ###
#### Initialize subject, one scan: ####
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --inputfile /path/to/image1.nii.gz`
#### Initialize subject, two scans: ####
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --inputfile /path/to/image1.nii.gz --inputfile /path/to/image2.nii.gz`
#### Rerun subject, talairach edits: ####
`/path/to/directory/scripts/Cross_talRerun.sh --subject 001`
#### Rerun subject, mask edits: ####
`/path/to/directory/scripts/Cross_maskRerun.sh --subject 001`
#### Rerun subject, cp edits: ####
`/path/to/directory/scripts/Cross_cpRerun.sh --subject 001`
#### Rerun subject, wm edits: ####
`/path/to/directory/scripts/Cross_wmRerun.sh --subject 001`
#### Rerun subject, gm edits: ####
`/path/to/directory/scripts/Cross_gmRerun.sh --subject 001`

## Longitudinal

### Cross ###
#### Initialize subject, time 1, two scans: ####
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --timepoint 1 --inputfile /path/to/image1.nii.gz --inputfile /path/to/image2.nii.gz`
#### Initialize subject, time 2, one scan: ####
`/path/to/directory/scripts/Cross_Initialize.sh --subject 001 --timepoint 2 --inputfile /path/to/image1.nii.gz`
#### Rerun subject, time 1, talairach edits: ####
`/path/to/directory/scripts/Cross_talRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, mask edits: ####
`/path/to/directory/scripts/Cross_maskRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, cp edits: ####
`/path/to/directory/scripts/Cross_cpRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, wm edits: ####
`/path/to/directory/scripts/Cross_wmRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, gm edits: ####
`/path/to/directory/scripts/Cross_gmRerun.sh --subject 001 --timepoint 1`

### Base ###
#### Initialize base, timepoints 1 & 2: ####
`/path/to/directory/scripts/Base_Initialize.sh --subject 001 --timepoint 1 --timepoint 2`
#### Rerun base, timepoints 1 & 2, talairach edits: ####
`/path/to/directory/scripts/Cross_talRerun.sh --subject 001 --timepoint 1 --timepoint 2`
#### Rerun subject, timepoints 1 & 2, mask edits: ####
`/path/to/directory/scripts/Cross_maskRerun.sh --subject 001 --timepoint 1 --timepoint 2`
#### Rerun subject, timepoints 1 & 2, cp edits: ####
`/path/to/directory/scripts/Cross_cpRerun.sh --subject 001 --timepoint 1 --timepoint 2`
#### Rerun subject, timepoints 1 & 2, wm edits: ####
`/path/to/directory/scripts/Cross_wmRerun.sh --subject 001 --timepoint 1 --timepoint 2`
#### Rerun subject, timepoints 1 & 2, gm edits: ####
`/path/to/directory/scripts/Cross_gmRerun.sh --subject 001 --timepoint 1 --timepoint 2`

### Long ###
#### Initialize subject, time 1: ####
`/path/to/directory/scripts/Long_Initialize.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, talairach edits: ####
`/path/to/directory/scripts/Long_talRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, mask edits: ####
`/path/to/directory/scripts/Long_maskRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, cp edits: ####
`/path/to/directory/scripts/Long_cpRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, wm edits: ####
`/path/to/directory/scripts/Long_wmRerun.sh --subject 001 --timepoint 1`
#### Rerun subject, time 1, gm edits: ####
`/path/to/directory/scripts/Long_gmRerun.sh --subject 001 --timepoint 1`