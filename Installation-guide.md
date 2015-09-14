# Installation Guide

After project compilation, you can launch build_install.sh. This script will create a directory named scheduler_install. This directory can be tarred and copied into target system.

After untarring it into target system, you can launch the install.sh script. After this, you have to create /etc/scheduler.conf; you can use as an example the file scheduler.conf.example.

The install.sh script, install all needed files into /opt/scheduler. It install also a start/stop script under /etc/init.d.

I know that this guide is far to be completed, but it's a start point. In next days (or week) i'll make a more detailed guide.