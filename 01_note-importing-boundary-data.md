How to import boundary data for Geolevels app:

    sudo -u postgres psql --command="CREATE DATABASE geolevels WITH OWNER vagrant;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE geolevels TO vagrant;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" geolevels
    import all .backup files to the geolevels database (pgrestore or pgadmin)
    workon opendims
    cdvirtualenv
    cd src/opendims
    python populate_geolevels.py