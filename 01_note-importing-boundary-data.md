\# How to import boundary data for Geolevels app (skip if geolevels database is already prepared):

    sudo -u postgres psql --command="CREATE DATABASE geolevels WITH OWNER vagrant;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE geolevels TO vagrant;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" geolevels
    import all .backup files to the geolevels database (pgrestore or pgadmin)
    pg_restore --host localhost --port 5432 --username "vagrant" --dbname "geolevels" --no-password  --verbose "/path/to/backup/dir/*.backup"

\# Rebuilding Open-DiMS database from scratch (must have geolevels database prepared from previous step):

    \# on host git bash shell
    git pull origin master # pull the latest commit that requires rebuilding db
    \# ssh to Vagrant VM
    workon opendims
    cd ~/opendims/opendims
    sudo -u postgres psql --command="DROP DATABASE IF EXISTS opendims;"
    sudo -u postgres psql --command="CREATE DATABASE opendims WITH OWNER vagrant;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE opendims TO vagrant;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" opendims
    python manage.py migrate # Install migrations
    python manage.py loaddata geolevels/fixtures/*.json # populate additional Province and City
    python manage.py loaddata reports/fixtures/*.json # populate Source and Disaster tables
    python manage.py loaddata waterlevel/fixtures/*.json # populate WaterGate tables
    python manage.py loaddata common/fixtures/*.json # set default sites domain to localhost
    python manage.py loaddata website/fixtures/*.json # import default categories
    python populate_geolevels.py
    python manage.py createsuperuser # admin admin123
    ../run_server.sh
    \# Done!
