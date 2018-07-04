**The following steps are required to configure the database.**

Ensure that all migrations have been run:: 

    python manage.py migrate

Create the climate models, institutes, experiments, etc. in the database::

    scripts/prepopulate_db.py

Create the variable requests from the spreadsheet::

    scripts/populate_variable_request.py

Create the data requests for each institute from the spreadsheet::

    scripts/populate_data_request.py

**The following cron jobs are required.**

=====  ==========  ==========================================================================================
Host   User        Script
=====  ==========  ==========================================================================================
cron   jon         */5 * * * * <DMT_dir>/scripts/run_primavera send_emails.py
cron   jon         37 * * * * <DMT_dir>/scripts/run_primavera create_root_chown_list.py
?      ag          Change owner to jseddon
?      ag          Backup database
=====  ==========  ==========================================================================================

