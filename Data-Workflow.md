![Data Workflow](https://docs.google.com/drawings/d/1wMdApIg7KiaSPt2eEOs6dklRfLayXhq6C10ScKdVlD8/pub?w=1109&h=1371)

The following steps take place:

1. `create_root_chown_list.py` is run by a cron job in Jon's account on the server `cron`. This writes out the path of any directories that contain newly completed submissions to `~jseddon/primavera/root_cron/primavera/root_cron/`.

1. A cron job set-up by CEDA runs to chown any submission directories identified in the previous step to Jon.

1. A cron job (not currently running) will call `submit_validation.py`. This will find any submission directories that have been chowned to Jon and will submit LOTUS jobs to validate these submissions.

To be continued.....