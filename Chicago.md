# Chicago Summer of Learning updates to Open Badger

## Overview

In Summer 2013, Open Badger will be used to issue open badges as part of the Summer of Learning initiative, in partnership with the Chicago Mayors Office, the MacArthur Foundation and Hive Chicago. Several requirements of the program will drive Open Badger development for the 2nd and 3rd quarters of 2013. This is a high level plan of the functionality necessary, and will be updated with specific Github issues as they are created.

## Narratives

The following scenarios will be enabled by features worked on in the coming weeks, they're based on [user stories](https://docs.google.com/spreadsheet/ccc?key=0AjRCI6wKXeyodEhSVDhZTmVjVHkwN2R0ZFlVSkJHaGc#gid=13) created by the joint CSOL planning team. Each story references features described below.

### The learners first badge

1. _Onsite Badge_ The learner attends a program at a library on robotics. When the program is complete, they receive a printed paper that includes a url and a claim code. When they visit the url, they're prompted to enter the claim code. The learner is given a claim code that also identifies if they are over or under 13. When they enter the claim code, they're issued a badge for completing the program, which is then pushed to their backpack. requires: multi-org COPPA admin

2. [_Finding Portal Programs_](https://github.com/mozilla/CSOL-site/issues/3) The learner sees an ad on a bus for the CSOL and goes to the CSOL Portal. They find a listing of available programs and filter them based on their interests. Filters include things like location, STEAM classification and age level. When the learner finds a program they're interested in, they click through to the issuer's site where they find details about participating in the program. requires: org-programs consume feed

3. _Finding an Online Challenge_ The learner finds a program through the CSOL portal that takes them to an online challenge. The challenge is listed on the CSOL portal the same way any other program is listed. A filter is available to show "available online". When the learner visits the online challenge, they may be prompted to create a user account on that site to complete the challenge.

4. _Doing an Online Challenge_ The learner participates in the online platform challenge through Open Badger. The learner finds links to the work they need to do, and where to submit the final work. When the learner is done with their work, they submit a link to the published artifact on the Open Badger site. An evaluator confirms the artifact and submits awards the user a badge. The learner finds out about the badge through an email.

### Portal specific

5. _Creating a CSOL account_ The learner arrives at the CSOL portal and chooses to create an account. By creating an account, the user is creating an account that Open Badger can use to issue badges, the backpack can use to carry badges, and the trust pieces necessary for Open Badger to push badges to the backpack automatically. requires user

### The learner finds another program to participate in

1. _Through the backpack_ [recommend]

## Open Badger Features

1. [multi-org] Multiple organizations per instance of Open Badger. [57](https://github.com/mozilla/openbadger/issues/57)
2. [COPPA] COPPA compliant workflow for users under the age of 13. [58](https://github.com/mozilla/openbadger/issues/58) More detail on the [COPPA](COPPA) wiki page.
3. [org-programs] Extend organization definition to include more detailed description of individual programs.(TBD)
3. [white-label] White label design to make it more flexible and not Moz branded by default.
3. [feed] Feed of all program information, to be consumed by the program portal. [59](https://github.com/mozilla/openbadger/issues/59)
3. [admin] Add ability for orgs to issue badges via an administrative panel.
4. [user] Extend user model. (TBD)

## CSOL Portal Features

## SSO Platform

## Backpack Features

Some pieces of the program will be developed in the Mozilla Backpack,

1. [COPPA] COPPA compliant workflow for users under the age of 13.
2. [recommend] Recommend programs similar to the badges you've earned.
