# Java Swing AlarmClock Application

--------
Contents
========

1 ... Project Description

2 ... This Repository

3 ... Project Structure

4 ... Installation

	A) Just using the built jar file.
	B) AutoTools.
	C) Ubuntu.
	D) Debian and Raspbian.
	E) Windows msi installer.



-------------------------
1 ... Project Description
=========================

This is a GUI AlarmClock application implementing two independent alarms. Each
alarm can be set to 'Alarm At', eg 13:15, or 'Alarm In', eg 1 hour 10 mins.
Each alarm also incorporates a 'Snooze' button that will pause a ringing alarm
for 5 minutes.


---------------------
2 ... This Repository
=====================

AlarmClock is written in Java using NetBeans as an IDE. The project must be
maintained via NetBeans to preserve it's support files, (*.form, build.xml,
etc) which are tracked in git. The repository is also configured for Autotools.
The AutoTools files exist in parallel to the NetBeans files and do not conflict.


-----------------------
3 ... Project Structure
=======================

The NetBeans part of the project is expected to be used for development only.
Once development is complete AutoTools takes over to provide basic build and
packaging which downstream can be turned into debian, rpm etc packages.
AutoTools will build an end-user application consisting of:-

	The main application jar file.
	A bash start-up script.
	A manual page for the start-up script.
	A desktop file for a GUI start-up of the application. (It invokes the
	bash script).


------------------
4 ... Installation
==================

As a Java application it can run on many operating systems.

A) Using a jar
--------------
The easiest way to use a jar file is to compile and build within NetBeans. This
produces the application in the dist subdirectory. The application can then be
run using:-

	java -jar "dist/AlarmClock.jar"
		with the path modified as necessary.

N.B. If you wish to move the application to another location you *must* move the
relative subdirectory 'lib' with it. i.e. the jar and the lib directory must
maintain their relative relationship.

B)  AutoTools (configure and make) Installation
-----------------------------------------------

a) ... Download either the source or distribution tarball (the .tar.gz file)
	from:-

https://github.com/m-grant-prg/alarmclock-java/releases

b) ... Extract the tarball preserving the directory structure.

c) ... cd to the directory created.

d) ... If you downloaded the source tarball type 'autoreconf -if'

e) ... Type './configure'

f) ... As root or sudo, type 'make install clean'

(Quote marks are for textual clarity only).

To uninstall the package:

1 ... cd to the directory created in the above install process.

2 ... As root or sudo, type 'make uninstall clean'

C) Ubuntu Installation
----------------------
This script is available as an Ubuntu package hosted in a Personal Package
Archive (PPA). If you add this PPA to your software sources then you can easily
install, update and remove the package.

To view the details of this PPA please follow the link below:-
* 	https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils

To add this PPA to your system please type the following:-
* 	sudo apt-get install software-properties-common
* 	sudo add-apt-repository ppa:m-grant-prg/utils
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install alarmclock-java

To uninstall this package at any time please type:-
* 	sudo apt-get remove alarmclock-java

D) Debian and Raspbian Installation
-----------------------------------
Debian and Raspbian packages can be installed from a repository hosted at Bintray:-

To add this repository to your system please type the following:-
* 	sudo apt-get install software-properties-common apt-transport-https
* 	sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/utils stretch stable'
*  	wget -qO - https://bintray.com/user/downloadSubjectPublicKey?username=mgrantprg | sudo apt-key add -
*  	sudo apt-get update

To install this script on your system for use please type the following:-
*  	sudo apt-get update
*  	sudo apt-get install alarmclock-java

To uninstall this package at any time please type:-
* 	sudo apt-get remove alarmclock-java

E) Windows installation
-----------------------
Another associated GitHub repository AlarmClockWindowsDist is available. This
repository provides the mechanism to produce a Windows msi installer package.
