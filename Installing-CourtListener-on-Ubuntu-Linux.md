# NEWS! NEWS! NEWS!

**2016-09-20 &mdash; For Immediate Release**

For years, this was the official guidance for installing CourtListener and all the related dependencies. But no more! In [issue #569][569] we automated this process so it's much easier. See the readme for details. 

These notes are still pretty good for the time being, but they'll slowly fall into obsolescence. 

For more information, contact Free Law Project.


# How To Install and Maintain CourtListener

## 0. UPDATE STATUS






This document should always be considered in flux. It works well about 95% of the time, if you are careful and everything properly falls into place. On the other hand, there are a *lot* of dependencies for CourtListener, so things do change underneath us from time to time, especially where dependencies are not version-locked. 

Please change this document if you discover errors or even just email us fixes for us to make.

## 1. Software Installation and Configuration
### 1.0. Operating System: Ubuntu GNU/Linux
This guide is written for people installing CourtListener either for development or production purposes, and is kept up to date as requirements and dependencies change. 

We also have a Vagrant Machine pre-configured for developers. Please find information [here][vm]. If you're able to run CourtListener directly with it, you will no longer have to follow this guide. If it is out of date, we will be happy to update it for you and release an updated image. Just ask.

In many cases we use the default version of software included with an operating system, but we are making an effort to do version locking in as many of our dependencies as possible as we proceed. 

CourtListener was initially run on Ubuntu Server 10.04.3 LTS. It is now run on [Ubuntu Server 14.04.* LTS][3].

After using the graphical installer for the OS, you can choose simply the OpenSSH server group of packages (and nothing else) and complete the Ubuntu installer.

Once you have a working Ubuntu system, it's onwards to getting dependencies.


### Dependencies

    sudo apt-get install autoconf automake antiword checkinstall curl daemon html2ps g++ gcc git imagemagick libmagickwand-dev libjpeg62 libjpeg62-dev libpng12-dev libtool libwpd-tools libxml2-dev libxslt-dev make ntp openjdk-7-jre poppler-utils postgresql postgresql-server-dev-all python-dev python-pip python-simplejson subversion tcl8.5 zlib1g-dev 

If this is a production machine, you'll also need:

    apache2 apache2-dev libapache2-mod-wsgi

The above will install a lot of dependencies. That's great. We'll install the Python dependencies once we have the CourtListener code.



### The CourtListener and Juriscraper Code: Setup

Set up a system-wide variable reflecting the CourtListener install location:

    sudo vi /etc/courtlistener
    # Add a line like:
    INSTALL_ROOT="/var/www/courtlistener"

And add another line to define how much memory Solr should receive. In a production machine this will be something like:

    CL_SOLR_XMX=30G

In a dev machine it might be:

    CL_SOLR_XMX=500M

Save the file, then load the variables by running:

    source /etc/courtlistener

You will now have a variable named $INSTALL_ROOT that you can access as needed during this guide, and which CourtListener itself will use to find what it needs. This is a linchpin of sorts.

Get the code from our repository:

    sudo mkdir -p $INSTALL_ROOT
    sudo chown -R www-data:www-data $INSTALL_ROOT
    cd $INSTALL_ROOT
    sudo -u www-data git clone https://github.com/freelawproject/courtlistener .

Set up a virtualenv:

    sudo pip install virtualenvwrapper

Then edit `~/.bashrc` to have the following lines:

    export WORKON_HOME=$HOME/.virtualenvs
    export PROJECT_HOME=$HOME/Devel
    source /usr/local/bin/virtualenvwrapper.sh

Now set up your virtual environment:

    cd ..
    sudo mkdir .virtualenvs
    sudo chown -R www-data:www-data .virtualenvs
    sudo -u www-data virtualenv .virtualenvs/courtlistener
    source .virtualenvs/courtlistener/bin/activate

You are now inside the virtualenv, and you should see that your prompt changed. Link up the Django installation with our admin pages:

    PYTHON_SITES_PACKAGES_DIR=`python -c "from distutils.sysconfig import get_python_lib; print get_python_lib()"`
    sudo -u www-data ln -s $PYTHON_SITES_PACKAGES_DIR/django/contrib/admin/media $INSTALL_ROOT/cl/assets/media/adminMedia

Install the Python dependencies:

    cd $INSTALL_ROOT
    sudo -H -u www-data ../.virtualenvs/courtlistener/bin/pip install -r requirements.txt 
    sudo -H -u www-data ../.virtualenvs/courtlistener/bin/pip install --index-url https://code.stripe.com --upgrade stripe

Update the court seals by running:

    sudo -H -u www-data ../.virtualenvs/courtlistener/bin/update-seals

Create a directory for CourtListener's logs:

    sudo mkdir /var/log/courtlistener
    sudo chown -R www-data:www-data /var/log/courtlistener

Install Juriscraper, our scraping framework by following the instructions on [its homepage][1].

Test it in ipython to make sure everything worked:

    ipython
    import juriscraper
    exit()

CourtListener divides settings into multiple settings files which are read into memory in alphabetical order, with later files overriding earlier ones. By default there are two files, '05-private.py' and '10-public.py'. The private file is special to each installation and contains customizations that make it distinct from the production site and which cannot be checked into version control. Since 10 comes after 05, any settings in 10-public.py will take precedence over settings in 05-private.py. A sample file, '05-private.example' is provided for new installations, and we'll configure it next. 

First, copy the example file to 05-private.py:

    sudo cp $INSTALL_ROOT/cl/settings/05-private.example $INSTALL_ROOT/cl/settings/05-private.py

You'll need three passwords for your settings file '05-private.py' (two on a dev machine). Create them by doing this as many times as necessary:

    python -c 'from random import choice; print "".join([choice("abcdefghijklmnopqrstuvwxyz0123456789") for i in range(50)]);'

In `05-private.py`, copy one of the long random strings in to the settings file '05-private.py' as your database password, one as the Django SECRET_KEY.

Fill in other fields such as admin name and email address, if needed. For the various payment variables, you'll need to gather those by creating accounts at the various websites, or you may be able to get them by emailing install-help@freelawproject.org. 


### Install Judge Pics

The Judge Pics repository is a collection of judicial portraits that we use in various places. Install it with:

    sudo git clone https://github.com/freelawproject/judge-pics /usr/local/judge_pics
    sudo ln -s /usr/local/judge_pics `python -c "from distutils.sysconfig import get_python_lib; print get_python_lib()"`/judge_pics

Again, you might find more up to date instructions [in the repository itself][judge-pics].



### Install the Reporters DB

The [Reporters DB](https://github.com/freelawproject/reporters-db) is a database of all the reporters that we know about. It's used for finding citations across opinions. 

Install it with:

    sudo git clone https://github.com/freelawproject/reporters-db /usr/local/reporters_db
    sudo ln -s /usr/local/reporters_db  `python -c "from distutils.sysconfig import get_python_lib; print get_python_lib()"`/reporters_db


### PhantomJS

If this is a development machine, you'll need to install phantomjs on it to run tests. To install phantomjs, simply: 

    # download the correct version of the binary
    cd /tmp
    wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2

    # Unpack it
    tar -x -f phantomjs-2.1.1-linux-x86_64.tar.bz2 
 
    # And copy it to the correct location
    sudo cp phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/phantomjs/phantomjs

    # Install chrome and selenium, linking chromedriver to your path
    sudo apt-get install selenium chromium-chromedriver
    sudo ln -s "/usr/lib/chromium-browser/chromedriver" /usr/bin/chromedriver


### Database: PostgreSQL

Set the postgres user's password:

    sudo -u postgres psql postgres
    postgres=# alter user postgres with password 'the-super-user-password';
    postgres=# \q

Open the postgres config file:

    sudo vi /etc/postgresql/9.3/main/pg_hba.conf

Look for the lines below and change 'peer' to 'md5' twice:

    # Database administrative login by Unix domain socket
    local   all             postgres                                md5

    # TYPE  DATABASE        USER            ADDRESS                 METHOD

    # "local" is for Unix domain socket connections only
    local   all             all                                     md5

Restart postgres to activate the changes. In `SysV` systems:

    sudo service postgresql restart

Or, with `systemd`:

    sudo systemctl restart postgresql

Then create the user:

    createuser -U postgres django --pwprompt --createdb
    Enter password for new role: [enter the long random password from 10-private.conf]
    Enter it again: [enter the long random password from 10-private.conf]
    Password: [enter the postgres password you set a moment ago]

Restart postgres again. SysV:

    sudo service postgresql restart

Systemd:

    sudo systemctl restart postgresql

Have the django postgres user create the courtlistener database:

    createdb -U django -E utf8 -O django courtlistener -T template0

If you wish to be able log into the database using manage.py, set up a .pgpass file in your home directory. The file should look like this:

    ↪ more ~/.pgpass 
    localhost:5432:*:postgres:your-password
    localhost:5432:courtlistener:django:your-password

And it needs special permissions:

    chmod 0600 .pgpass

Test this with:

    cd $INSTALL_ROOT
    manage.py dbshell
    courtlistener=> \q




### Search: Solr

The following installs Solr, an extremely powerful search engine that CourtListener uses. Complete the following commands:

    cd /usr/local/
    sudo wget https://archive.apache.org/dist/lucene/solr/4.10.4/solr-4.10.4.tgz
    sudo tar -x -f solr-4.10.4.tgz
    sudo mv solr-4.10.4 solr
    sudo mkdir /var/log/solr
    
    # Solr is now installed. The following sets the config and schema files from the CourtListener code.
    sudo mv /usr/local/solr/example/solr/collection1/conf/solrconfig.xml /usr/local/solr/example/solr/collection1/conf/solrconfig.orig
    sudo ln -s -f $INSTALL_ROOT/Solr/conf/solrconfig.xml /usr/local/solr/example/solr/collection1/conf/solrconfig.xml

    sudo cp -r /usr/local/solr/example/solr/collection1 /usr/local/solr/example/solr/audio
    sudo cp -r /usr/local/solr/example/solr/collection1 /usr/local/solr/example/solr/person
    sudo cp -r /usr/local/solr/example/solr/collection1 /usr/local/solr/example/solr/recap
    
    # Use Python to create a "core" in Solr for the oral argument, person, docket and opinion search:
    sudo -H -u www-data ../.virtualenvs/courtlistener/bin/python ./manage.py shell
    >>> from cl.lib.solr_core_admin import create_default_cores
    >>> create_default_cores()


### Webserver: Apache

This section is for production machines only (dev machines can use Django's `manage.py runserver` command instead):

    # Install a special extension to Apache that we need.
    sudo apxs2 -cia $INSTALL_ROOT/apache/mod_xsendfile.c
    sudo ln -s $INSTALL_ROOT/apache/courtlistener.com.conf /etc/apache2/sites-available/courtlistener.com.conf
    # Now edit /etc/apache2/sites-available/courtlistener.com.conf to replace instances of 'courtlistener.com' with 
    # whatever domain name you'll be using. Also, if you're not using Piwik you can delete those lines from the config,
    # and if you've installed in a non-default location, you will want to update some of the paths in this file.
    # If you plan to use the rewrite engine to block bots, run:
    sudo a2enmod rewrite headers
    # If you plan to use ssl, run:
    sudo a2enmod ssl
    # Add your site to apache
    sudo a2ensite courtlistener.com.conf
    # And start up apache with init.d
    sudo service apache2 reload
    # Or with systemd:
    sudo systemctl reload apache2

Apache will be complaining about its fully qualified domain name, if you haven't set it yet. Don't worry.



### Task Management: celery and redis

Skip this section on dev machines, which do just fine, thank you, without all this infrastructure.

#### Background

CourtListener runs a task server called Celery for two main reasons. First, it gets long-running processes off the main thread. For example, when a new oral argument file is added, it needs to be transcoded into a high-quality MP3. We **could** do that during the scraping process, but it's better to send that task to a task server, which will run it off the main thread, updating the database and returning any necessary files.

The second reason we run a task queue is to get around Python's infamous Global Interpreter Lock (GIL). By using Celery, we can run highly-distributed processes such as indexing millions of database records from Solr, and we can do it across as many processes as we configure. 

The third reason we run a task queue is because it allows you to run tasks on a separate server from the main web server. We don't yet have this set up, but we will need to soon, and we're laying the groundwork now. 

A task server has two main parts. The first is a task broker, which keeps a database of tasks that need to be completed. We use Redis for this purpose, and we previously used RabbitMQ. The second part is the worker daemon, which receives tasks from Django and puts them in the Broker, while also getting tasks from the Broker in order to fulfill them.


#### Installing Redis

Installing Redis takes a moment. The place to begin is by [following the instructions on their site][install-redis]. Do not bother with the configuration steps, however. We'll do those next.

With those steps complete, Redis is installed but unconfigured and without log rotation. Let's get the configuration in place. Open `/etc/redis/6379.conf` (should have been created by your installation) and add the following line to the bottom:

    include /etc/redis/redis_cl_overrides.conf

That will include the customizations we've set up. Link up that file from the CL source code:

    sudo ln -s $INSTALL_ROOT/scripts/etc/redis_cl_overrides.conf /etc/redis/redis_cl_overrides.conf

We need a directory for logs:

    sudo mkdir /var/log/redis

Test your setup by starting redis:

    sudo service redis_6379 start

And then checking one of the customized settings:

    redis-cli
    127.0.0.1:6379> CONFIG GET daemonize
    1) "daemonize"
    2) "yes"

If `daemonize` returns `no`, something is amiss. Else, we press on!


#### Celery

Getting Celery installed and configured is [very difficult][so], but you'll be happy to know most of it is now done for you. Again, if you're on a dev machine, you can skip this step. Otherwise, to set up Celery, you need to simply link up the celery configuration file by running:

    sudo cp $INSTALL_ROOT/scripts/etc/celeryd /etc/default/celeryd
    
Normally we'd do a `ln` instead, but it won't allow that. You'll want to look into that file and see the settings it has provided for you. Some interesting assumptions there.
    

### Configure daemon and log management

There are two popular ways that things are daemonized in the Linux world. The older way is called `SysV` and it uses init scripts. The new way is called `systemd` and uses unit scripts. In Ubuntu 15.04, the switch was made from SysV to systemd, so depending on the version of your OS you'll need to take a different route here.


#### Using `init` and `logrotate`

If you are using Ubuntu 14.10 or older, you can use our init scripts and logrotate scripts like so:

    sudo ln -s $INSTALL_ROOT/scripts/init/solr /etc/init.d/solr
    sudo ln -s $INSTALL_ROOT/scripts/init/scraper /etc/init.d/scraper
    sudo ln -s $INSTALL_ROOT/scripts/init/celeryd /etc/init.d/celeryd
    
    # Logrotate requires *copies* of the files, not symlinks. (See https://superuser.com/questions/793013/)
    sudo cp $INSTALL_ROOT/scripts/log/* /etc/logrotate.d/
    

If this is a production machine, you can configure any of these to start up automatically with:

    sudo update-rc.d solr defaults
    sudo update-rc.d celeryd defaults
    sudo update-rc.d redis_6379 defaults  # Usually done in Redis installation
    sudo update-rc.d scraper defaults

Starting and stopping daemons is done with:

    sudo service solr start
    sudo service solr stop
    
And the status can be checked with:

    sudo service solr status

Logs will be located at /var/log/{solr|celery|juriscraper}/.
    

#### Using `systemd`

`systemd` turns a lot of the `SysV` idioms on their head. To install the `systemd` unit scripts, do the following (note that Celery is broken! The script provided by Celery is no good, and you'll need to tweak it. There's no working script in the codebase, so you're headed into uncharted territory, and we'd appreciate a fix.):

    sudo cp $INSTALL_ROOT/scripts/systemd/solr.service /etc/systemd/system/
    sudo cp $INSTALL_ROOT/scripts/systemd/celery.service /etc/systemd/system/
    sudo cp $INSTALL_ROOT/scripts/systemd/juriscraper.service /etc/systemd/system/
    
And to install their log configurations run:

    sudo cp scripts/systemd/solr.conf /etc/systemd/journald.conf.d/
    sudo cp scripts/systemd/celery.conf /etc/systemd/journald.conf.d/
    sudo cp scripts/systemd/juriscraper.conf /etc/systemd/journald.conf.d/

If `journald.conf.d` doesn't exist, feel free to create it.

If this is a production machine, you can enable these scripts to start automatically with something like:

    sudo systemctl enable {solr|celery|scraper}
    
By default, `systemd` doesn't save logs between reboots. To do so, create a folder and then restart the journalling service:

    sudo mkdir /var/log/journal/
    sudo systemctl restart systemd-journald

Starting and stopping our services is done with:

    sudo systemctl {start|stop} {solr|celery|scraper}
    
Status can be obtained with:

    sudo systemctl status {solr|celery|scraper}
    
And logs can be followed with:

    journalctl -u {solr|celery|scraper} -f
    

### Populate the database
To set up the DB schemas and initial data, run the following:

    cd $INSTALL_ROOT
    python manage.py syncdb
    You just installed Django's auth system, which means you don't have any superusers defined.
    Would you like to create one now? (yes/no): yes
    Username (Leave blank to use 'mlissner'):
    E-mail address: mlissner@michaeljaylissner.com
    Password:
    Password (again):
    Superuser created successfully.


If this data appears stale from what's live on the site (this happens frequently when we add new jurisdictions), request an update by asking us to run:

    manage.py dumpdata search.court --indent=2 | sudo tee search/fixtures/court_data.json.



### OCR: Tesseract
Somewhat optional in dev machines, but required for tests to pass.

Install the dependencies:

    sudo apt-get install imagemagick libpng12-dev zlib1g-dev autoconf automake
    wget https://github.com/tesseract-ocr/tesseract/archive/3.04.01.zip
    wget https://tesseract-ocr.googlecode.com/files/tesseract-ocr-3.02.eng.tar.gz
    wget https://github.com/DanBloomberg/leptonica/archive/v1.73.zip
    unzip 3.04.01.zip
    unzip v1.73.zip     
    tar -x -f tesseract-ocr-3.02.eng.tar.gz

    # Install leptonica
    cd leptonica-1.73
    chmod +x configure
    ./configure 
    make
    sudo make install

    # Install tesseract
    cd ../tesseract-3.04.01
    ./autogen.sh
    ./configure (use configure --disable-openmp to disable parallelization and get better batch performance in 4.x)
    make
    sudo make install
    sudo ldconfig

    # Move your OCR data over to support wacky legal fonts
    sudo cp $INSTALL_ROOT/OCR/eng.traineddata /usr/local/share/tessdata/



### Libav Tools

Also required for tests to pass. [Libav](https://libav.org/) contains the audio conversion tools, specifically the `avconv` audio-video converter.

```bash
sudo apt-get install libav-tools
```

## Additional Software Installation and Configuration for Mirror/Site Maintainers
* Automated Tasks: cron jobs
* Sending Emails Securely: sendmail + DKIM + hostname
* Remote Backups: rsnapshot


## Contact
For assistance with these instructions, please contact install-help@free.law

[1]: https://github.com/freelawproject/juriscraper/
[2]: http://releases.ubuntu.com/12.04/
[vm]: https://free.law/2016/03/01/its-easier-than-ever-to-contribute-to-courtlistener-and-free-law-project/
[3]: https://wiki.ubuntu.com/TrustyTahr/ReleaseNotes
[17]: https://github.com/freelawproject/courtlistener/issues/287
[install-redis]: http://redis.io/topics/quickstart
[so]: http://stackoverflow.com/questions/33560026/how-to-configure-celery-daemon-with-django
[judge-pics]: https://github.com/freelawproject/judge-pics/#installation
[569]: https://github.com/freelawproject/courtlistener/issues/569