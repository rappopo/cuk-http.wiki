## http:clearUploadDir

This task is responsible to remove old files that get uploaded and saved in temporary upload folder. By default, this task is scheduled to start every 45 minutes and checks every file that is older than 24 hours.

You can change the settings through the config file in `<data-dir>/config/http.json` as described in [install & setup](Install-&-Setup).

#### Settings

- `maxAge`: how long is a file considered to be old enough to trash. Enter value in unit of time. Defaults to `24h`.
- `exclude`: exclude files or directories related to the upload directory. Files/directories will be excluded if they match `<dir/or/file>*` pattern. All dirs & files should be relative to the upload directory.

