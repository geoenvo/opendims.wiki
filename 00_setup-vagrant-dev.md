`v0.2 last update 27 Mar 2016`

\# install virtualbox 4.3.36-105129 https://www.virtualbox.org/wiki/Download_Old_Builds_4_3

\# install vagrant 1.8.1 https://www.vagrantup.com/downloads.html

\# open command prompt

\# add ubuntu 14.04 box manually (download box @ https://atlas.hashicorp.com/ubuntu/boxes/trusty64/versions/20160209.0.0/providers/virtualbox.box)

    vagrant box add trusty64 file:///c:/path/to/trusty64.box

\# cd to source code dir and clone repo

    git clone https://github.com/geoenvo/opendims.git
    cd opendims

\# rename Vagrantfile.example to Vagrantfile

    cp Vagrantfile.example Vagrantfile

\# adjust the vagrantfile to local dev env and start the vm

    vagrant up

\# wait until provisioning completes (+- 20 minutes on 1 mbps connection)

\# ssh to the vm and activate the opendims virtualenv

    vagrant ssh
    workon opendims
    cd opendims/opendims

\# run initial migration (install database tables)

    python manage.py migrate

\# Collect static files

    python manage.py bower install
    python manage.py collectstatic

\# Load default Open-DiMS data

    python manage.py loaddata geolevels/fixtures/*.json
    python manage.py loaddata reports/fixtures/*.json
    python manage.py loaddata reportaggregator/fixtures/*.json
    python manage.py loaddata reporting/fixtures/*.json
    python manage.py loaddata waterlevel/fixtures/*.json
    python manage.py loaddata common/fixtures/*.json
    python manage.py loaddata website/fixtures/*.json

\# Create geolevels database and populate Open-DiMS Geolevels app
    
    # Restore all .backup files to geolevels database with pgadmin client or pg_restore
    # pg_restore --host localhost --port 5432 --username "vagrant" --dbname "geolevels" --password  --verbose "*.backup"
    
    # Adjust database connection settings if necessary
    # nano populate_geolevels.py
    
    python populate_geolevels.py

\# Create the superuser account

    python manage.py createsuperuser
    # admin admin123

\# Enable Django crontab jobs

    python manage.py crontab add

\# Test by running the development server

    python manage.py runserver 0.0.0.0:8000
    or
    ../run_server.sh

\# Or run using supervisord

    # cd to directory with supervisord.conf.example file
    mv supervisord.conf.example supervisord.conf
    supervisord -n -c supervisord.conf

\# Finally, on host computer browser open http://localhost:8000
