# Installing the PRIMAVERA DMT

## Installing dependencies

All of these are installed root...

Git, Python, django etc...

`$ yum install -y git`

NOTE: Django 1.8+ requires Python2.7!!! But Python2.7 isn't in standard repo.

Decided to use jasmin_scivm to get this, using instructions here: 

https://github.com/cedadev/jasmin_scivm/wiki/Installation

`$ rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm`

`$ rpm -Uvh http://dist.ceda.ac.uk/yumrepo/RPMS/ceda-yumrepo-0.1-1.ceda.el6.noarch.rpm`

`$ yum install -y python2.7`

`$ yum install -y python27-virtualenv`

`$ yum install -y python27-setuptools`

If you need X-windows and maybe to run Firefox locally then install:

`$ yum install -y firefox`

`$ yum -y groupinstall "X Window System"`

For the database let's use **Postgres**:

`$ yum install -y gcc`

`$ yum install -y postgresql-server postgresql-devel`

`$ service postgresql initdb`

Set Postgres to connect with a password rather than an Ident server (or `sudo apt-get install oidentd` to install one):

`$ vi /var/lib/pgsql/data/pg_hba.conf` and change the three lines at the end from the form:

`local   all         all                               ident`

to 

`local   all         all                               md5`

`$ service postgresql start`

Postgres automatically creates the local `postgres `user, use that to create db:

`$ sudo -u postgres createdb pdata_test`

`$ sudo -u postgres createdb pdata_prod`

Create a user for the app:

`$ sudo -u postgres createuser --no-createrole --no-superuser --no-createdb --pwprompt pdata`

Restart the service to pick up the changes:

`$ service postgresql restart`

Test you can connect with:

`$ psql -U pdata pdata_test`

The software requires cf_units for time conversions and so install its prerequisites:

`$ sudo yum install -y udunits`

`$ yum install -y python27-netCDF4`

## Installing the app in a virtual environment

As root, create `primavera` user:

`$ useradd primavera`

As `primavera`, clone the repository, then set up a python virtual environment and install django and local dependencies there.

Sudo to `primavera` user and go to home directory:

`$ sudo su primavera`

`$ cd ~`

Clone the repository, create the `virtualenv`, activate it and then install dependencies (requirements) within the `virtualenv`:

`$ git clone https://agstephens@github.com/agstephens/primavera-dmt`

`$ virtualenv-2.7 --system-site-packages venv`

`$ . venv/bin/activate`

`$ pip install -r primavera-dmt/requirements.txt`

`$ pip install cf_units`

Go into the app directory and create the `settings_local.py` django config file based on the template provided:

`$ cd primavera-dmt`

`$ cp pdata_site/settings_local.py.tmpl pdata_site/settings_local.py`

`$ # edit SECRET_KEY in: pdata_site/settings_local.py`

`$ vi pdata_site/settings_local.py`

Make a directory for the temporary (sqlite) database:

`$ mkdir db`

Set the Django settings module environment variable:

`$ export DJANGO_SETTINGS_MODULE=pdata_site.settings`

Create the database, create an admin superuser (for the web interface):

`$ python manage.py migrate`

`$ python manage.py createsuperuser  # primadmin/spring`

Set the `PYTHONPATH` environment variable:

`$ export PYTHONPATH=.`

Run a test to generate some content in the db:

`$ python test/test_workflow.py`

Run the django service (under `localhost:8000`:

`$ python manage.py runserver`

View it at:

http://localhost:8000/

You can run firefox locally on the server and view it at the URL above.

## Moving the app to run through Apache

Install Apache and wsgi:

`$ yum install -y httpd mod_wsgi`
