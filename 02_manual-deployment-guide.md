`v0.1 last update 11 Nov 2016`

##### Open-DiMS on clean Ubuntu 14.04 Server (Trusty Tahr) deployment steps

\# Add PostgreSQL repo
    
    sudo touch /etc/apt/sources.list.d/pgdg.list
    echo 'deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main' | sudo tee --append /etc/apt/sources.list.d/pgdg.list > /dev/null
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
    sudo apt-get update

\# Install dependencies
    
    sudo apt-get install -y build-essential python-pip python-dev libpq-dev python-software-properties software-properties-common git-core libjpeg8-dev libfreetype6-dev libz-dev libjpeg-dev apache2 libapache2-mod-wsgi gettext redis-server

\# Install PostgreSQL with PostGIS
    
    sudo apt-get install -y postgresql-9.3 postgresql-contrib-9.3 postgresql-9.3-postgis-2.1

\# Install GeoDjango dependencies (GDAL, GEOS, PROJ.4)

    sudo apt-get install -y binutils libgeoip1 libproj-dev gdal-bin python-gdal

\# Configure PostgreSQL for MD5 authentication

    sudo cp /etc/postgresql/9.3/main/pg_hba.conf /etc/postgresql/9.3/main/pg_hba.conf.orig
    echo 'local all all md5' | sudo tee --append /etc/postgresql/9.3/main/pg_hba.conf
    echo 'host all all 0.0.0.0/0 md5' | sudo tee --append /etc/postgresql/9.3/main/pg_hba.conf
    
    sudo cp /etc/postgresql/9.3/main/postgresql.conf /etc/postgresql/9.3/main/postgresql.conf.orig
    echo "listen_addresses = '*'" | sudo tee --append /etc/postgresql/9.3/main/postgresql.conf
    
    sudo service postgresql restart

\# Create Open-DiMS database with PostGIS enabled and assigned to new role (adjust postgrespassword and dbpassword)
    
    sudo -u postgres psql --command="ALTER USER postgres WITH PASSWORD 'postgrespassword';"
    sudo -u postgres psql --command="CREATE ROLE opendims LOGIN PASSWORD 'dbpassword' NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;"
    sudo -u postgres psql --command="CREATE DATABASE opendims WITH OWNER opendims;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE opendims TO opendims;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" opendims

\# Install and enable virtualenvwrapper

    cd ~
    sudo pip install virtualenv virtualenvwrapper
    echo 'export WORKON_HOME=$HOME/.virtualenvs' | tee --append ~/.bashrc
    echo 'source /usr/local/bin/virtualenvwrapper.sh' | tee --append ~/.bashrc
    source .bashrc

\# Create and activate Open-DiMS virtualenv

    mkvirtualenv --no-site-packages opendims
    workon opendims

\# Clone repo and install Open-DiMS requirements

    cd ~
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs
    sudo npm install -g phantomjs-prebuilt@2.1.7
    sudo npm install -g casperjs@1.1.1
    mkdir www
    cd www
    git clone https://github.com/geoenvo/opendims.git
    cd opendims
    pip install -r requirements.txt
    nodeenv -p --prebuilt
    workon opendims
    npm install -g bower@1.7.7

\# Configure local_settings.py or production.py and run initial migration (install database tables)

    cd opendims
    cp opendims/settings/production.py.example opendims/settings/production.py
    
    # Set ALLOWED_HOSTS with the site's domain name
    # Adjust DATABASE connection settings using the opendims database
    # Enter new SECRET_KEY value using http://www.miniwebtool.com/django-secret-key-generator/
    # Enter default email settings
    vi opendims/settings/production.py
    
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
    
    sudo -u postgres psql --command="CREATE DATABASE geolevels WITH OWNER opendims;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE geolevels TO opendims;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" geolevels
    
    # Restore all .backup files to geolevels database with pgadmin client or pg_restore
    pg_restore --host localhost --port 5432 --username "opendims" --dbname "geolevels" --password  --verbose boundary_prov.backup boundary_kab.backup boundary_kec.backup boundary_kel.backup boundary_rw.backup 
    
    # Adjust database connection settings to use the opendims database
    vi populate_geolevels.py
    
    python populate_geolevels.py

\# create the superuser account

    python manage.py createsuperuser

\# Enable Django crontab jobs

    python manage.py crontab add

\# test by running the development server

    python manage.py runserver 0.0.0.0:8000
    or
    ../run_server.sh
    # Press ctrl-c to kill server

\# On browser open http://SERVERADDRESS:8000

\# Configure apache web server (replace "user" in path with the actual user on the server)

    sudo vi /etc/apache2/sites-available/opendims.conf
        <VirtualHost *:80>
            ServerAdmin webmaster@localhost
            # ServerName  example.com
            # ServerAlias www.example.com

            Alias /robots.txt /home/user/www/opendims/opendims/static/robots.txt
            Alias /favicon.ico /home/user/www/opendims/opendims/static/favicon.ico
            
            Alias /static /home/user/www/opendims/opendims/static
            <Directory /home/user/www/opendims/opendims/static>
                Require all granted
            </Directory>
            
            Alias /uploaded /home/user/www/opendims/opendims/uploaded
            <Directory /home/user/www/opendims/opendims/uploaded>
                Require all granted
                LimitRequestBody 10485760
            </Directory>
            
            <Directory /home/user/www/opendims/opendims/opendims>
                <Files wsgi.py>
                    Require all granted
                </Files>
            </Directory>
            
            ErrorLog /home/user/www/logs/opendims_error.log
            CustomLog /home/user/www/logs/opendims_access.log combined

            WSGIDaemonProcess opendims python-path=/home/user/www/opendims/opendims:/home/user/.virtualenvs/opendims/lib/python2.7/site-packages
            WSGIProcessGroup opendims
            WSGIScriptAlias / /home/user/www/opendims/opendims/opendims/wsgi.py
        </VirtualHost>
    mkdir ~/www/logs
    sudo gpasswd -a www-data user
    sudo a2dissite 000-default
    sudo a2ensite opendims
    sudo service apache2 restart

\# Run the rq workers using supervisord

    # cd to directory with supervisord-rq.conf.example file
    mv supervisord-rq.conf.example supervisord-rq.conf
    vi supervisord-rq.conf
    # edit directory, environment, user for [program:rqscheduler] and [program:rqworker]
    # run supervisord in opendims screen session
    screen -S opendims
    workon opendims
    supervisord -n -c supervisord-rq.conf
        or run script: ./run_supervisord-rq.sh
    # exit screen session by pressing: ctrl-A and then press d key

\# On browser open http://SERVERADDRESS

\# Change the default localhost domain at http://SERVERADDRESS/admin/sites/site/1/change/

\# Done!
