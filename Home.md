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