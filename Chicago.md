# Chicago Summer of Learning updates to Open Badger

## Overview

In Summer 2013, Open Badger will be used to issue open badges as part of the Summer of Learning initiative, in partnership with the Chicago Mayors Office, the MacArthur Foundation and Hive Chicago. Several requirements of the program will drive Open Badger development for the 2nd and 3rd quarters of 2013. This is a high level plan of the functionality necessary, and will be updated with specific Github issues as they are created.

## Narratives

The following scenarios will be enabled by features worked on in the coming weeks, they're based on [user stories](https://docs.google.com/spreadsheet/ccc?key=0AjRCI6wKXeyodEhSVDhZTmVjVHkwN2R0ZFlVSkJHaGc#gid=13) created by the joint CSOL planning team. Each story references features described below.

### The learners first badge

1. _Onsite Badge_ The learner attends a program at a library on robotics. When the program is complete, they receive a printed paper that includes a url and a claim code. When they visit the url, they're prompted to enter the claim code. When they enter the claim code, they're issued a badge for completing the program, which is then pushed to their backpack. If the user is under the age of 13, they're asked for a parent's email address. The parent is emailed, and asked to confirm the badge. requires: multi-org COPPA admin

2. [_Finding Portal Programs_](https://github.com/mozilla/CSOL-site/issues/3) The learner sees an ad on a bus for the CSOL and goes to the CSOL Portal. They find a listing of available programs and filter them based on their interests. Filters include things like location, STEAM classification and age level. When the learner finds a program they're interested in, they click through to the issuer's site where they find details about participating in the program. requires: org-programs consume feed

3. _Finding an Online Challenge_ The learner finds a program through the CSOL portal that takes them to an online challenge. The challenge is listed on the CSOL portal the same way any other program is listed. A filter is available to show "available online". When the learner visits the online challenge, they may be prompted to create a user account on that site to complete the challenge.

4. _Doing an Online Challenge_ The learner participates in the online platform challenge entirely through the iRemix site, where they have created a separate account. When the learner is done with their work, they submit the artifact through the iRemix site. When the challenge is complete and a badge is awarded, it can be pushed to the backpack. Alternatively, iRemix can issue the badge through Open Badger, using the provided API. (this is how Webmaker / Thimble issues badges)

### Portal specific

5. _Creating a CSOL account_ The learner arrives at the CSOL portal and chooses to create an account. By creating an account, the user is creating an account that Open Badger can use to issue badges, the backpack can use to carry badges, and the trust pieces necessary for Open Badger to push badges to the backpack automatically. requires user

### The learner finds another program to participate in

1. _Through the backpack_ [recommend]

## iRemix / Challenge Platform Features (applies to all Issuers)

1. Provide feed of available programs / organizations.
2. Submit badge data to Open Badger for any badges that could result in a cumulative "leveling up" badge. i.e. city badges.


## Open Badger Features

1. [multi-org] Multiple organizations per instance of Open Badger. [57](https://github.com/mozilla/openbadger/issues/57)
2. [COPPA] COPPA compliant workflow for users under the age of 13. [58](https://github.com/mozilla/openbadger/issues/58) More detail on the [COPPA](COPPA) wiki page.
3. [org-programs] Extend organization definition to include more detailed description of individual programs.(TBD)
3. [white-label] White label design to make it more flexible and not Moz branded by default.
3. [feed] Feed of all program information, to be consumed by the program portal. [59](https://github.com/mozilla/openbadger/issues/59)
3. [admin] Add ability for orgs to issue badges via an administrative panel.
3. [consume] Consume feeds of program information from other issuer platforms. [60](https://github.com/mozilla/openbadger/issues/60)
4. [user] Extend user model. (TBD)

## CSOL Portal Features

## Backpack Features

Some pieces of the program will be developed in the Mozilla Backpack,

1. [COPPA] COPPA compliant workflow for users under the age of 13.
2. [recommend] Recommend programs similar to the badges you've earned.

## Timeline

Work will be grouped into 2 week milestones,

* [0 Mise en Place 3/08/13](https://github.com/mozilla/openbadger/issues?milestone=9&state=open)
* [1 Applesauce 3/22/13](https://github.com/mozilla/openbadger/issues?milestone=4&state=open)
* [2 Banana Bread 4/5/13](https://github.com/mozilla/openbadger/issues?milestone=5&state=open)
* [3 Cucumber 4/19/13](https://github.com/mozilla/openbadger/issues?milestone=6&state=open)
* [4 Dumpling 5/3/13](https://github.com/mozilla/openbadger/issues?milestone=7&state=open)
* [5 Egg Salad 5/17/13](https://github.com/mozilla/openbadger/issues?milestone=8&state=open)
