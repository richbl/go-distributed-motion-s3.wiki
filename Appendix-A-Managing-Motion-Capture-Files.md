While **DMS<sup>3</sup>** does not generate image or videos files, as part of an installed motion detection application such as [Motion](https://motion-project.github.io/), these applications can often generate many large files in a very short period of time.

One solution that we've used successfully while running **DMS<sup>3</sup>** is to install and configure the [Old-Files-Delete script](https://github.com/richbl/old-files-delete) on all client devices running the **DMS<sup>3</sup>Client** component. Properly configured, the Old-Files-Delete script will run periodically as a [cron job](https://en.wikipedia.org/wiki/Cron), and keep the overall disk consumption of image and video files well maintained.

From the project site:

> **Old-Files-Delete** (`old_files_delete.sh`) is a [bash](https://en.wikipedia.org/wiki/Bash_%28Unix_shell%29) script to recursively delete files older than (n) number of days. `run_old_files_delete.sh` is a related script intended to be used for making unattended script calls into `old_files_delete.sh` (*e.g.*, running cron jobs).
