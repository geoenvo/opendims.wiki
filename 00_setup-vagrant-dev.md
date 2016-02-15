\# install virtualbox 4.3.36-105129 https://www.virtualbox.org/wiki/Download_Old_Builds_4_3

\# install vagrant 1.8.1 https://www.vagrantup.com/downloads.html

\# open command prompt

\# add ubuntu 14.04 box manually (download box @ https://atlas.hashicorp.com/ubuntu/boxes/trusty64/versions/20160209.0.0/providers/virtualbox.box)

    vagrant box add trusty64 file:///c:/path/to/trusty-server-cloudimg-amd64-vagrant-disk1.box

\# cd to source code dir and clone repo

    git clone https://github.com/geoenvo/opendims.git
    cd opendims

\# rename Vagrantfile.example to Vagrantfile

    cp Vagrantfile.example Vagrantfile

\# adjust the vagrantfile to local dev env and start the vm

    vagrant up

\# wait until provisioning completes

\# ssh to the vm and activate the opendims virtual env

    vagrant ssh
    workon opendims
    cdvirtualenv
    cd src
    ls

\# if opendims project dir does not exist run: python django-admin.py startproject

    cd opendims

\# run initial migration

    python manage.py migrate

\# create the superuser account

    python manage.py createsuperuser

\# test by running the development server

    python manage.py runserver 0.0.0.0:8000

\# On host computer browser open http://localhost:8000
