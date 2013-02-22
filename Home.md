# Open Badger

## What is it?
OpenBadger is a lightweight [OBI compliant badge](http://openbadges.org) issuing platform.  It will make creating and issuing badges easy for non-technical users.

We've done some [Speculation] of what the Badger will do.

## Goal
Recreate the badge issuing process used on [openbadges.org](http://openbadges.org) as a hosted platform for community use, as well as a installable server framework for self hosted badge issuing.  

![BADGES EVERYWHERE](http://assets0.ordienetworks.com/misc/anchorman-flute.gif)

*BADGES EVERYWHERE*

OBI badges _seem_ complicated, but are actually pretty simple to issue.  This [blog post](http://weblog.lonelylion.com/2012/03/22/earn-a-badge-issue-a-badge/) explains the basics of issuing a badge, which boils down to file hosting.  OpenBadger will simplify the process by allowing a badge issuer to define and issue badges through a simple web app, and provide a javascript client library for integrating the badges with an existing site.

## Getting Involved


## Summer Campaign
The initial release of OpenBadger will coincide with the start of the [Mozilla Foundation Summer Webmaker Campaign](https://wiki.mozilla.org/Foundation_Summer_2012_Campaign_Roadmap).  A few user stories have been developed for the badge portion of the campaign, though they're not definitive.  They're copied here, as they give some sense of what we're going for...

### Kitchen Table issuing
A family navigates to the activity site, learns some stuff and completes an activity.  At the end of the activity, they're told that they earned a badge.  To collect their badge, they're told they'll need to create their badge backpack.  To get started, they just need to enter an email address they want the backpack to be associated with.  They see a disclaimer that explains their email won't be used for anything other than an identifier for their backpack.  The explanation also mentions that this is part of Mozilla's Persona product.

*One thing to note - it will be an individual that earns a badge/gives email address/etc. Or if we can issue it to multiple people through the activity (which would be cool, not sure how to do that), each person would have to provide an email and create the Backpack

*Also - a lot of people might not be on an activity site - some will be on Mozilla sites, some on other external sites and some working offline. So we need to think about where the badge is issued in these cases.

When they enter their email, a lightboxed pop-in explains that they're setting up a Mozilla Persona account, which will tie their backpack to their email.  If they haven't already set up the account, they'll have to confirm their email address via the normal Persona methods.  After their Persona account is established, the badge is presented to them, they click to accept it, and then are taken to their backpack with tooltips overlayed.  A button on the page allows them to go back to the origin site so they can continue to earn more badges.

*A button on the beta.openbadges.org site allows user to go back to any origin site from which the user landed in the backpack?
When they complete a second activity, they're told that they should enter the email associated with their backpack to collect that badge.  When they do that, they're taken through the same process (minus the signing up for Persona & tooltips).

*Friction*

1. What if they want to issue the badge to every member of the family?
1. Is Persona confusing if you've never used it before?
1. What if we can't be sure everyone is working from the same site?

### The issuers perspective (MoFo badge creators)
A MoFo campaign administrator goes to openbadger.org. They create a MoFo account, which gives them http://mozillafoundation.openbadger.org. A description of the Mozilla Foundation, with links to their badges lives at http://mozillafoundation.openbadger.org.
The administrator creates a badge by uploading a PNG of the badge and describing the Criteria for earning the badge.  The badge gets its own url at http://mozillafoundation.openbadger.org/somebadge and a criteria url at http://mozillafoundation.openbadger.org/somebadge.criteria.html

The administrator develops the online assets for the badge, including lessons, quizzes, etc in their own system. The development team includes a page at the end of the _earning process_ that includes a script tag
 
    <script src="http://mozillafoundation.openbadger.org/badger.js"></script>

Then, they include a field to collect the users email address (see above in the earners story), and tie that to a JS call:
    
    <script>
    Badger.earn('somefamily@earner.com', 'http://mozillafoundation.openbadger.org/somebadge.criteria.url');
    </script>
    
With all the appropriate bits to connect the form to the call.  We can possibly give them a more simplified include process similar to including Disqus comments on a page.

### The Tech
All of the above were influenced by the implementation of OpenBadges.org's lightweight Badges101 issuer 'system.'  A badge is really just a handful of things,
  
1. A PNG
1. A hosted criteria
1. A hosted assertion for each issued badge

Building a badge system that can handle those three things is borderline trivial, but still unapproachable for a large subsection of the Badge issuing world, or unnecessarily difficult for a site that just wants to issue a handful of badges without the burden of maintaining a user system.

The Openbadges.org implementation uses a custom JS framework for issuing the assertions, and a hard coded html page for the criteria url.  The idea behind the user stories in this doc is to create a simple system for hosting PNG's, criteria, and assertions, with a web app to create the static assets and a  JS API that creates the per badge assertion.

*Open Questions*:
How do we localize the badges?  is this an OBI thing, or a openbadger thing?

