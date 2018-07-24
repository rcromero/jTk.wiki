# Welcome to the Java Trekking (jTk) wiki!

A long time ago I've created an application for Palm using Java to help me with calculations during my hiking/trekking contests in Brazil and this wiki tells a little about the sport and my attempt to recreate it for different/new technologies. 

Before continue, let me give you some background how this sport/contest works.

## A Little Background

The general idea/goal of the sport (Regularity Trekking as I call it) is do the same thing people do in a regularity rally... but on foot!
> A regularity rally, also called time-speed-distance or TSD rally, is a type of motorsport rally with the object of driving each segment of a Course in a specified time at a specified average speed. The rally is usually conducted on public roads, but sometimes includes off-road and track sections. Contestants usually compete in teams composed of an amateur driver and navigator. Teams usually start a regularity rally at fixed intervals, creating a field that is spread along the course. (https://en.wikipedia.org/wiki/Regularity_rally).

To join the contest you must have a team of minimum three people and maximum of six using the following gear:
* required: compass, calculator, watch
* recommended: bottle of water, sun cream, repellent, trekking boot, dry cloths, hat/cap, sunglasses

The team needs to complete the organization's pre-defined circuit, described in a rally-book/spreadsheet each one gets, losing as minimum points as possible. 

### The Score System
You score points when you are penalized - so everybody starts with zero points - here we say "we loose points instead score points".
> TODO - complete it 

### Common Roles and Tasks
You are not allowed to carry/use GPS devices to track your traveled distance. To do this task, someone in your team needs to count his/her steps and calculate it.
-- there's another forbidden device which I don't remember its name now.
> TODO - complete it 

### My Experience
My first contest was in December of 2000. A company called "Enduro a pé" from Vitória promoted and organized it.

> TODO - complete the background.

My timeline when I had participated trekking as a competition:
* Enduro a Pé, 2000/2004 (ES/BRA)
* Enduro de Aventura, 2003/2005 (ES/BRA)
* Campeonato Brasileiro de Trekking 2004 (GUARAPARI/ES/BRA)
* Rally a Pé, 2005/2006 (RS/BRA)

> TODO - complete the background.

## Back to the App

These were the Palm device models I had:
* m100
* m130
* Z1

The first version of the app was created to run in the m100, I bought two devices because I was concerned if they could survive in the outdoor for at least one day. However it was a good device with great features: mono-color, back-light (for night trekkings), beep-sounds, -- but it has only 2MB memory to install your apps and data, and you have to manage the two AA batteries life to last all the contest that could be more than 6 hours. I could swap the batteries with new ones but its internal battery wasn't working anymore, and it makes me loose all the device data.

>TODO - complete palm devices handling memories

Original JVM/JDK used SuperWaba!
>TODO - write more about SuperWaba!

Now, I'm rewriting the code, from scratch, now using Oracle JDK 8.
>TODO - Goals

## Progress Diary

### 2018/Jul 23
Project is on hold.

### 2018/May 28
Version 0.5.1 and 0.5.2 are ready featuring JQuery and AngularJS.

### 2018/May 23
Version 0.5 is ready featuring HTML interface using javascript, css and ajax interacting with REST service of Jersey/Moxy. It's time to review what will come next! 👍

### 2018/April 11
Versions 0.2, 0.3 and 0.4 were released. I chose to use a Git in my local environment to get used to it and so far so good. A backlog list of features/enhancements was created. First operational version is already running, but only in my desktop for now with Swing interface and local file persistence. I've also upgrade all unit tests to use JUnit 5 (Jupiter's API).

### 2018/April 03
Version 0.1 with basic calculation features is ready to upload to a software configuration management (SCM) system, which I'm choosing now. I started to use SCM tools in 2000, and since that I worked with many tools like PVCS VM, CVS, SVN, Visual Source Safe, TFS and ?reserved?. I have enough experience to work with different SCM or build/release tools.

### 2018/March Middle 
Project was started during my OCP Java 8 exam preparation. I've achieved the certification and after that I decided to continue to work in this code.