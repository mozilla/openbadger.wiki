# Single Sign On

## Problem

The [Chicago](Chicago) summer of learning portal needs several key apps to act as a single system, with unified log in and account management. In addition, solving the [COPPA](COPPA) issue in a single place is a good thing.

## The solution

Create a single sign on service that uses features of Persona to allow authentication to be be shared between applications. Although the concept is similar to traditional SSO services, the implementation is different and leverages specific features of Persona.

The Open Badges issue [524](http://github.com/mozilla/openbadges/issues/524) describes the core process. Additional features will be added to the service, including information about the user and a flag set that signals if the user is under the age of 13.

## Participant requirements

Although the core implementation is straightforward, participants will be accessing sensitive information and will need to meet the following requirements,

1. Security review by Mozilla security team
2. Privacy review by Mozilla privacy team
3. COPPA compliance review by Mozilla counsel
4. Platform code review by Open Badges team
5. Applications will be hosted by Mozilla on Mozilla hardware. Direct access to data will be dependent on Mozilla privacy review.
6. Applications will need white label design, so that UI is consistent across applications. Design feedback will come from partner design firm.