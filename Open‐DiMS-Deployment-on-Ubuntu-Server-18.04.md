# Open-DiMS Deployment on Ubuntu Server 18.04

## Description

Last updated: 26 April 2022

## Requirements

* Ubuntu Server (tested on version 18.04.6)

## Installation

### Initial configuration

```
# set server timezone
date
sudo dpkg-reconfigure tzdata
  Asia
  Jakarta

# configure static ip address for server
sudo nano /etc/netplan/00-installer-config.yaml
  network:
      ethernets:
          enp0s3:
              dhcp4: no
              addresses: [192.168.1.234/24]
              gateway4: 192.168.1.1
              nameservers:
                addresses: [8.8.8.8,8.8.4.4]
      version: 2
sudo netplan apply
ifconfig
ping google.com

# update and upgrade to latest packages
sudo apt update
sudo apt upgrade -y

# reboot to finalize update
sudo reboot
```

### Install base libraries and virtualenv (Python Virtual Environment)

```
cd ~
sudo apt update
sudo apt install -y build-essential python-pip python-dev software-properties-common git
sudo pip2 install virtualenv virtualenvwrapper
echo 'export WORKON_HOME=$HOME/.virtualenvs' | tee --append ~/.bashrc > /dev/null
echo 'source /usr/local/bin/virtualenvwrapper.sh' | tee --append ~/.bashrc > /dev/null
source ~/.bashrc

# install extra dependencies
sudo apt install -y libjpeg8-dev libfreetype6-dev libz-dev libjpeg-dev apache2 libapache2-mod-wsgi gettext redis-server unzip
```

### Install PostgreSQL, PostGIS, and devel library

```
# do not use default postgresql 10
#sudo apt install -y postgresql postgresql-contrib libpq-dev postgis

# use postgresql 9.6 from postgresql repo
sudo touch /etc/apt/sources.list.d/pgdg.list
echo 'deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main' | sudo tee --append /etc/apt/sources.list.d/pgdg.list > /dev/null
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt update
sudo apt install -y postgresql-9.6 postgresql-contrib-9.6 postgresql-9.6-postgis-2.4 libpq-dev
  Ok

# install GeoDjango dependencies (GDAL, GEOS, PROJ.4)
sudo apt install -y binutils libgeoip1 libproj-dev gdal-bin python-gdal

# check postgresql version
pg_config --version
  PostgreSQL 9.6.24

# configure postgresql for password authentication
sudo cp /etc/postgresql/9.6/main/pg_hba.conf /etc/postgresql/9.6/main/pg_hba.conf.orig
echo 'local all all md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
echo 'host all all 127.0.0.1/32 md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
sudo cp /etc/postgresql/9.6/main/postgresql.conf /etc/postgresql/9.6/main/postgresql.conf.orig
echo "listen_addresses = '*'" | sudo tee --append /etc/postgresql/9.6/main/postgresql.conf > /dev/null
sudo systemctl restart postgresql

# !!!only for development: allow connecting to db from any host
echo 'host all all 0.0.0.0/0 md5' | sudo tee --append /etc/postgresql/9.6/main/pg_hba.conf > /dev/null
sudo systemctl restart postgresql
```

### Prepare Open-DiMS PostgreSQL role and database

```
# set password for postgres user
sudo -u postgres psql --command="ALTER USER postgres WITH PASSWORD 'postgresuserpassword';"

# create opendims role
sudo -u postgres psql --command="CREATE ROLE opendims LOGIN PASSWORD 'opendimspassword' NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;"

# create opendims database
sudo -u postgres psql --command="CREATE DATABASE opendims WITH OWNER opendims;"
sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE opendims TO opendims;"
sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology; CREATE EXTENSION pg_trgm;" opendims

sudo -u postgres psql opendims --command="GRANT ALL ON ALL TABLES IN SCHEMA public to opendims;"
sudo -u postgres psql opendims --command="GRANT ALL ON ALL SEQUENCES IN SCHEMA public to opendims;"
sudo -u postgres psql opendims --command="GRANT ALL ON ALL FUNCTIONS IN SCHEMA public to opendims;"

# test connection to db
psql -h localhost -U opendims opendims
  opendimspassword
  \d
  \q

# check postgis version
sudo -u postgres psql -d opendims -c "SELECT postgis_full_version()"
  POSTGIS="2.4.4 r16526" PGSQL="96" GEOS="3.7.1-CAPI-1.11.1 27a5e771" PROJ="Rel. 4.9.3, 15 August 2016" GDAL="GDAL 2.2.3, released 2017/11/20" LIBXML="2.9.4" LIBJSON="0.12.1" LIBPROTOBUF="1.2.1" TOPOLOGY RASTER
```

### Create a new virtualenv and pull the source code from the Open-DiMS repo

```
# create a new virtualenv called 'opendims'
mkvirtualenv opendims
lsvirtualenv

# install nodejs, phantomjs, casperjs
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt install -y nodejs npm
sudo npm install -g phantomjs-prebuilt@2.1.13
sudo npm install -g casperjs@1.1.3

# clone from git clone https://github.com/geoenvo/opendims.git
cd ~
mkdir www && cd www
git clone https://github.com/geoenvo/opendims.git
cd opendims
chmod u+x *.sh

# install all requirements
cat requirements.txt
  Django==1.9.2
  psycopg2==2.6.1
  django-ckeditor==5.0.3
  pytz==2015.7
  django-bower==5.1.0
  nodeenv==0.13.6
  django-import-export==0.4.2
  django-leaflet==0.18.0
  django-crispy-forms==1.6.0
  django-registration-redux==1.4
  django-related-admin==0.3.0
  django-autocomplete-light==3.1.5
  djangorestframework==3.3.2
  Pillow==3.1.1
  djangorestframework-gis==0.10.1
  django-filter==0.13.0
  python-magic==0.4.11
  django-crontab==0.7.1
  xhtml2pdf==0.0.6
  html5lib==1.b8
  django-simple-captcha==0.5.1
  django-categories==1.4.2
  django-image-cropping==1.0.3
  easy-thumbnails==2.3
  tweepy==3.5.0
  -e git+https://github.com/geoenvo/django-screamshot#egg=django_screamshot
  django-absoluteuri==1.2.0
  supervisor==3.3.0
  redis==2.10.5
  django-redis==4.4.3
  rq==0.6.0
  django-rq==0.9.1
  rq-scheduler==0.6.1
  django-sendsms==0.2.3
  django-embed-video==1.1.2
  django-colorfield==0.1.10
  django-activity-stream==0.6.3
  raven==5.27.1
pip install -r requirements.txt
nodeenv -p --prebuilt -n 8.10.0
workon opendims
which node
node -v
npm install -g bower

# verify that the packages are installed
pip list
  Package                   Version     Location
  ------------------------- ----------- ------------------------------------------------------
  backports.csv             1.0.7
  certifi                   2021.10.8
  chardet                   4.0.0
  click                     7.1.2
  contextlib2               0.6.0.post1
  croniter                  1.3.4
  defusedxml                0.7.1
  diff-match-patch          20200713
  Django                    1.9.2
  django-absoluteuri        1.2.0
  django-activity-stream    0.6.3
  django-appconf            1.0.1
  django-autocomplete-light 3.1.5
  django-bower              5.1.0
  django-categories         1.4.2
  django-ckeditor           5.0.3
  django-colorfield         0.1.10
  django-crispy-forms       1.6.0
  django-crontab            0.7.1
  django-embed-video        1.1.2
  django-filter             0.13.0
  django-image-cropping     1.0.3
  django-import-export      0.4.2
  django-leaflet            0.18.0
  django-mptt               0.8.7
  django-redis              4.4.3
  django-registration-redux 1.4
  django-related-admin      0.3.0
  django-rq                 0.9.1
  django-screamshot         0.6.1.dev0  /home/user/.virtualenvs/opendims/src/django-screamshot
  django-sendsms            0.2.3
  django-simple-captcha     0.5.1
  django-timedeltafield     0.7.10
  djangorestframework       3.3.2
  djangorestframework-gis   0.10.1
  easy-thumbnails           2.3
  et-xmlfile                1.0.1
  html5lib                  1.0b8
  idna                      2.10
  jdcal                     1.4.1
  MarkupPy                  1.14
  meld3                     2.0.1
  nodeenv                   0.13.6
  oauthlib                  3.1.0
  odfpy                     1.4.1
  openpyxl                  2.6.4
  Pillow                    3.1.1
  pip                       20.3.4
  psycopg2                  2.6.1
  PyPDF2                    1.26.0
  python-dateutil           2.8.2
  python-magic              0.4.11
  pytz                      2015.7
  PyYAML                    5.4.1
  raven                     5.27.1
  redis                     2.10.5
  reportlab                 3.5.59
  requests                  2.27.1
  requests-oauthlib         1.3.1
  rq                        0.6.0
  rq-scheduler              0.6.1
  setuptools                44.1.1
  six                       1.16.0
  supervisor                3.3.0
  tablib                    0.14.0
  tweepy                    3.5.0
  unicode-slugify           0.1.1
  urllib3                   1.26.9
  wheel                     0.37.1
  xhtml2pdf                 0.0.6
  xlrd                      2.0.1
  xlwt                      1.3.0

# fix for getting rqworker running when using dev server, install locally to virtualenv
workon opendims
npm install -g phantomjs-prebuilt@2.1.13
npm install -g casperjs@1.1.3

# Configure local_settings.py or production.py and run initial migration (install database tables)
cd opendims
cp opendims/settings/production.py.example opendims/settings/production.py

# Set ALLOWED_HOSTS with the site's domain name
# Adjust DATABASE connection settings using the opendims database created above
# Enter new SECRET_KEY value using http://www.miniwebtool.com/django-secret-key-generator/
# Enter default email settings
nano opendims/settings/production.py
  # generate new secret key from https://miniwebtool.com/django-secret-key-generator/
  SECRET_KEY = 'NEW_SECRET_KEY'
  
  ALLOWED_HOSTS = ['opendims.domain']
  
  DATABASES = {
      'default': {
          'ENGINE': 'django.contrib.gis.db.backends.postgis',
          'NAME': 'opendims',
          'USER': 'opendims',
          'PASSWORD': 'opendimspassword',
          'HOST': 'localhost',
          'PORT': '5432',
      }
  }

!!!! libgeos-dev breaks django 1.9.x due to version name
  GEOSException: Could not parse version info string "3.7.1-CAPI-1.11.1 27a5e771"
  WORKAROUND instead of upgrading django
  https://stackoverflow.com/questions/18643998/geodjango-geosexception-error
  workon opendims
  cdvirtualenv
  cd lib/python2.7/site-packages/django/contrib/gis/geos
  cp libgeos.py libgeos.py.orig
  nano libgeos.py
      def geos_version_info():
          ####ver = geos_version().decode()
          ver = geos_version().decode().split(' ')[0]
  cd ~/www/opendims/opendims

# run database migrations to generate the db tables
python manage.py migrate

# Collect static files
python manage.py bower install
python manage.py collectstatic --noinput

# deactivate virtualenv
deactivate
```

### Open-DiMS db tables prep

```
mkdir ~/opendims_dbdumps

# upload db dumps to ~/opendims_dbdumps
  boundary_prov.backup
  boundary_kab.backup
  boundary_kec.backup
  boundary_kel.backup
  boundary_rw.backup
  boundary_rt.backup

cd ~/opendims_dbdumps

# Create geolevels database and populate Open-DiMS Geolevels app
sudo -u postgres psql --command="CREATE DATABASE geolevels WITH OWNER opendims;"
sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE geolevels TO opendims;"
sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" geolevels

# restore all .backup files to geolevels database with pgadmin client or pg_restore
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_prov.backup
  postgresuserpassword
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_kab.backup
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_kec.backup
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_kel.backup
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_rw.backup
pg_restore --host localhost --port 5432 --username "postgres" --dbname "geolevels" --password --verbose boundary_rt.backup

sudo -u postgres psql geolevels --command="GRANT ALL ON ALL TABLES IN SCHEMA public to opendims;"
sudo -u postgres psql geolevels --command="GRANT ALL ON ALL SEQUENCES IN SCHEMA public to opendims;"
sudo -u postgres psql geolevels --command="GRANT ALL ON ALL FUNCTIONS IN SCHEMA public to opendims;"

psql -h localhost -U opendims geolevels
  opendimspassword
  \d
  \q

# Adjust database connection settings to use the geolevels database and opendims role
cd ~/www/opendims/opendims
nano populate_geolevels.py
  conn = psycopg2.connect(
      "host='localhost' dbname='geolevels' user ='opendims' password='opendimspassword'"
  )

# Import the geolevels data to opendims db
workon opendims
python populate_geolevels.py > populate_geolevels.log

# Load default Open-DiMS data
python manage.py loaddata geolevels/fixtures/*.json
python manage.py loaddata reports/fixtures/*.json
python manage.py loaddata reportaggregator/fixtures/source.json
python manage.py loaddata reportaggregator/fixtures/keyword.json
python manage.py loaddata common/fixtures/*.json
python manage.py loaddata website/fixtures/activity_verb.json
python manage.py loaddata website/fixtures/flatpages_profile.json
python manage.py loaddata website/fixtures/categories_category.json
python manage.py loaddata website/fixtures/website_welcome.json
python manage.py loaddata reporting/fixtures/*.json
python manage.py loaddata waterlevel/fixtures/*.json

# create the superuser account
python manage.py createsuperuser
  admin
  admin@email.com
  opendimsadminpassword
# or alternative method below
python manage.py shell
    from django.contrib.auth.models import User
    User.objects.create_superuser('admin', 'admin@email.com', 'opendimsadminpassword')

# Enable Django crontab jobs
python manage.py crontab add

# test by running the development server
python manage.py runserver 0.0.0.0:8000
or
../run_server.sh
# On browser open http://SERVERADDRESS:8000
# Press ctrl-c to kill server
```

### Configure Apache web server

```
# Configure apache web server (replace "user" in path with the actual user on the server)
sudo nano /etc/apache2/sites-available/opendims.conf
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
# allow apache to access opendims home dir
sudo gpasswd -a www-data user
sudo a2dissite 000-default
sudo a2ensite opendims
sudo systemctl restart apache2

# Run the rq workers using supervisord
# cd to directory with supervisord-rq.conf.example file
cd ~/www/opendims
cp supervisord-rq.conf.example supervisord-rq.conf
nano supervisord-rq.conf
# edit directory, environment, user for [program:rqscheduler] and [program:rqworker]
    directory=/home/user/www/opendims/opendims
    environment=PATH="/home/user/.virtualenvs/opendims/bin"
    user=user

# run supervisord in opendims screen session
deactivate
screen -S workers
#supervisord -n -c supervisord-rq.conf
./run_supervisord-rq.sh
# exit screen session by pressing: ctrl-A and then press d key

# Add crontab entry for supervisord-rq.sh
crontab -e
    @reboot /home/user/www/opendims/run_supervisord-rq.sh

# On browser open http://SERVERADDRESS

# Change the default localhost domain at http://SERVERADDRESS/admin/sites/site/1/change/
  Domain name: SERVERADDRESS or opendims domain
  Display name: Open-DiMS

# backup clean opendims install db
cd ~/opendims_dbdumps

pg_dump --host 127.0.0.1 --port 5432 --username "postgres" --format custom --blobs --verbose --file "YYYYMMDD_opendims.backup" "opendims"
    postgresuserpassword
```

### Open-DiMS deployment done!

### ETC: notes

```
cd ~/opendims_dbdumps

# backup postgresql db
pg_dump --host 127.0.0.1 --port 5432 --username "postgres" --format custom --blobs --verbose --file "YYYYMMDD_opendims.backup" "opendims"
  postgresuserpassword
```
