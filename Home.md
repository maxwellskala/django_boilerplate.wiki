Welcome to the django_boilerplate wiki! This is actually just a test for an Odysys wiki since I don't have the privileges to write theirs.


# Dev Onboarding
Following this guide (on a Mac) will result in a local dev environment on your machine.

## Necessary installs
* Java (for Netbeans): https://www.java.com/en/download/mac_download.jsp
* Netbeans (choose the lightest package with PHP): https://netbeans.org/downloads/index.html
* Git-Tower (trial): http://www.git-tower.com/
* Sequel Pro: http://www.sequelpro.com/
* MAMP PRO (Try Now button): https://www.mamp.info/en/mamp-pro/
* if you for some reason don't have a Github account, create one now!

## Setup Git-Tower
Open the newly installed Tower app and go through the straightforward linkup process with your (possibly newly created) Github account.

Then, get invited to the Odysys organization on Github and you should see in Tower some repositories to clone. Choose app, booking, and hosting for now. Clone them to wherever you keep your code on your machine (create a folder if need be) -- this should've been chosen during the Tower setup process.

## Setup MAMP PRO
Open the newly installed MAMP PRO app -- you should start on the "General" tab. You will need to make some changes in a few of the tabs; this guide will take you through them tab by tab.

### General
Press the button that says "Set ports to 80, 443 & 3306".

Under "Run Apache/MySQL server as user:" ensure that your username is selected, e.g. "yourusername (Apache) / yourusername (MySQL)".

Check only the top checkbox at the bottom of the "General" tab, leaving the bottom three unchecked.

### Hosts
Add a host (the plus sign in the bottom left). Name it app-dev.odysys.com. Towards the bottom-right there should be a "Document root" section. Select the "app" directory you cloned into your code folder.

Now select the "SSL" tab (a sub-tab of "Hosts", found above where you set "Document root"). Check the "SSL" box and press "Create self-signed certificate" and select a sane folder for them to live in (probably the top level of your code folder).

Add another host and name it hosting-dev.odysys.com. Set the "Document root" to the "hosting" directory you cloned into your code folder. In the "SSL" tab, check the "SSL" box and select the previously created .crt and .key files as appropriate.

Repeat the previous step, but name the new host booking-dev.odysys.com and set the "Document root" to the "booking" directory you cloned into your code folder.

### PHP
Change "Default version" to 5.4.42.

### MySQL
Change the password to something that isn't "root".
Check "Allow network access to MySQL" and then check "only from this Mac" underneath it.


Now press the "Save" button in the bottom right (press "Yes" when asked to restart the servers).

## Setup Sequel Pro
Still within the MAMP PRO window and its "MySQL" tab, press the "Sequel Pro" button at the bottom of the window (this will launch Sequel Pro).

Now, in Sequel Pro select Database > Add Database (name it "dev_odysys"). Get ahold of a copy of the production database, and File > Import it.

## Setup Netbeans
To be continued.