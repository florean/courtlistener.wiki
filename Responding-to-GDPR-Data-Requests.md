This document describes how we respond to GDPR data export requests. At present, we don't have an automated way of doing those, so we just have to run some custom commands whenever we get a request.

------

## Process

1. Did they delete their account? If so, we can only email them if we have their email address in the GDPR request itself. That happens if their email address is their username. If we don't have their email address, that's the end of the line. If we do, proceed to step two...

2. Begin drafting a response email using the email template. 

3. Gather up all of the data listed in the email template and FK'ed to the user or user profile object.

Currently, some of this can be obtained with:

    cl && sudo -H -u www-data ../.virtualenvs/courtlistener/bin/python ./manage.py dumpdata auth.user --pks 11128 --indent 2
    cl && sudo -H -u www-data ../.virtualenvs/courtlistener/bin/python ./manage.py dumpdata users.userprofile --pks 11119 --indent 2

(You'll need to get the profile ID using Python.)

4. Once the data is in hand, make it into JSON files, or just paste it into the email itself. 

5. Send the email.
 - 