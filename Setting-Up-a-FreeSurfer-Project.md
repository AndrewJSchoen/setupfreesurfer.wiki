# Setup
Running the script with the `-h` option will output a help page, which lists the information below.
## Usage:
`setupfreesurfer [options] (--data_dir <dir> | -d <dir>) (--code_dir <dir> | -c <dir>) [(--freesurfer_home <dir> | -f <dir>)] [(--name <str> | -n <str>)] [--host <host>]`

| Flag(s)                              | Description   | Default |
| ------------------------------------ | ------------- | ------- |
| `-h` `--help`                        | Show this screen. | False |
| `-v` `--version`                     | Show the current version. | False   |
| `-l` `--longitudinal`                | Specify longitudinal processing. | False |
| `-n <str>` `--name <str>`            | Specify a name for the freesurfer processing. | None |
| `-d <dir>` `--data_dir <dir>`        | SUBJECTS_DIR will be a sub-directory, along with an analysis directory. | None |
| `-c <dir>` `--code_dir <dir>`        | Where the code should be placed. | None |
| `-f <dir>` `--freesurfer_home <dir>` | By default, FREESURFER_HOME env variable. Specify otherwise if needed. | None |
| `--host <host>`                      | Optional. Require running from a specific host. Specify "current" to use the current host. | None |


### Example (Non-Longitudinal Study, freesurfer home specified, no host specified):
`setupfreesurfer.py --data_dir /path/to/directory --code_dir /path/to/directory --freesurfer_home /apps/x86_64_sci7/freesurfer-latest`
### Example (Longitudinal Study, no freesurfer home specified, current host specified):
`setupfreesurfer.py -l -d /path/to/directory -c /path/to/directory --host current`