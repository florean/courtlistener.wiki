## Overview

This page serves the purpose of documenting the ways that things are configured in CourtListener, since they're a bit complex, and since a variety of compromises have been made.

## Goals

1. Try to make everything configurable that's practical. For example, let people install CourtListener wherever they want, and let them tinker with various settings.

1. Keep it as simple as possible. Make it clear where any variable is coming from.

1. Minimal or no duplication of the variables. Duplication of variables makes it hard to change them because they exist in multiple places.


## Where Settings Come From

Configuration variables are stored in one of three places:

 - *Django settings.* This contains all the settings that the web app needs in order to run. It has by far the most settings, and indeed it's broken up into multiple files.

 - *Ansible variables.* This contains settings that are specific to Ansible (like needing to know where the virtualenv is).

 - *A bash- and python-compatible file at /etc/courtlistener.* These settings are used by init scripts and things like that, but they can also be read by Python files if desired.

## What reads settings in

Settings are sucked in by:

 - Python code
 - Init/systemd scripts
 - Ansible playbooks

## Discussion

CourtListener is installed and managed using the Ansible system. Ansible has the capability of copying files around, creating files from templates, and editing certain lines of files. When CourtListener is initially installed, files are copied from Ansible and placed into locations like `/etc/courtlistener`, `/etc/init.d/juriscraper`, `/var/www/apache/sites-enabled/courtlistener.com.conf`, etc. These scripts need to know where CourtListener's code is installed, and need to know a few specific things like what to name their Celery worker, how much memory to give Solr, etc. 

`/etc/courtlistener` is an important file because it is generated when you install CourtListener, but it contains a copy of settings. This allows scripts like init scripts and the like to have a centralized place they can get their settings.

If you wish to override the values in /etc/courtlistener or those that are placed into the init scripts at installation, you can do so by passing values to the installation playbook via the command line. Those values will override the values in the `default.yml` file during the installation and will thus be set up permanently on your system.

Another class of settings are those that keep Django humming. These are settings like:

 - How are logs handled?
 - How do I connect to the DB?
 - Where's Redis?

These settings are stored in two files in the CourtListener repository. The first is `05-private.py`, and the second is `10-public.py`. The `public` file is distributed in the code, while the `private` file is generated for your installation by Ansible. It contains settings that are specific to your installation, like the connection to the DB or your cryptographic secret key.

These two files are read into Django in alphabetical order of their file name. This means that files with higher numbers (ie, 10-public.py) override those with lower numbers (ie, 05-private.py). This means that any variable you put in your private file that is also in the public file will have no effect. Generally, the files are set up in such a way that this is not a problem. However, if you want to override a value in `10-public.py`, you can certainly create a file called `15-private.py` (or similar), and go to town. Nothing stopping you.

## The net of it all

The net of all this is that an operational system:

 - Has settings that are deployed to various places on the system such as init scripts and apache configurations;
 - Has many settings in the settings directory of the CourtListener project, divided into private and public settings;
 - Has a file at `/etc/courtlistener` that contains a centralized place for various scripts to look up a few specific settings.

