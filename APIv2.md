# API v2

# Introduction

This documentation describes the Open Badger API (OBr), version 2. Version 1 of the API was meant for the Webmaker project. This version of the API adds functionality to support the Chicago Summer of Learning 2013 [CSOL] and the Webmaker Summer Campaign 2013.

Open Badger is based the idea of crediting users for behaviors and offering them badges based on those behaviors. It is inspired by the [Badgeville][] API.

Version 1 of the API introduced limited support for offline badging via 'claim codes', which became a very popular feature. Version 2 extends support for claim codes.

# Security Model

The API can be used anonymously, or on behalf of the users of Webmaker Applications. When used on behalf of users, an API request must receive an `auth` parameter containing a [JSON Web Token][JWT], signed by a shared secret that the API host and the client have established beforehand.

Requests made on behalf of users must have the `prn` claim set to a string representing the relevant user's email address in the JWT.

## Example

Here's an example JWT Claims Set that allows the token bearer to credit  foo@bar.org with `HYPERLINK` and `HTML_COMMENT` behaviors.

```json
{
  "iss": "https://thimble.webmaker.org",
  "aud": "https://badges.webmaker.org",
  "prn": "foo@bar.org",
  "exp": 1300819380
}
```

Note that the above object only represents a JWT Claims Set, and not a
full JWT; see [Example JWT][] in the JWT specification for a full example.

## Rejection

Any request that is rejected due to insufficient authorization returns a `403 Forbidden` status code with a JSON response like the following:

```json
{
  "status": "forbidden",
  "reason": "the user foo@bar.org cannot credit a behavior to baz@bar.org."
}
```

# Data Types

## Timestamps

Unless otherwise noted, all timestamps are JSON numeric values representing the number of seconds from 1970-01-01T0:0:0Z UTC until the specified UTC date/time. See [RFC 3339][] for details regarding date/times in general and UTC in particular.

## Shortnames

Each badge and behavior type has a unique, administrator-defined *shortname* that is used to identify it. A shortname consists only of ASCII alphanumeric characters, underscores, and hyphens. They must also begin with a letter (not an underscore or digit).

# Summary

The following endpoints are available to applications:

* GET `/v2/badges`
* GET `/v2/user`
* POST `/v2/user/mark-all-badges-as-read`
* POST `/v2/user/behavior/<shortname>/credit`

# Endpoints

## GET `/v2/badges`
Get information about all existing badge classes.

This is needed by Webmaker Applications to show information about available badges to users. It requires no authorization.

### Example
This endpoint returns `200 OK`:

```json
{
  "status": "ok",
  "badges": {
    "first-login": {
      "name": "First Login",
      "description": "Like a champion, you logged in, vanquishing all privacy policies and terms of service in your path.",
      "criteria": "Can log into a site that uses Persona for authentication.",
      "image": "https://wiki.mozilla.org/images/b/bb/Merit-badge.png",
      "behaviors": [
        { "name": "logged-in", "score": 1 }
      ],
      "prerequisites": ["some-other-badge"],
      "issuer": {
        "shortname": "some-org",
        "name": "Some Organization",
        "url": "http://some.org"
      },
      "program": {
        "shortname": "some-org-p1",
        "name": "My Program",
        "url": "http://some.org/p1"
      },
      "tags": ["13-18", "S", "T", "online"],
      "rubric": { ... }
    },
    ...
  }
}
```

`description` and `criteria` can contain HTML.

`behavior` is an array of objects, each object containing the shortname
of the behavior and the `score` for the behavior, which is the amount of
times the behavior must be credited before the badge is awarded. If the
array is empty, the badge is awarded based entirely on prerequisites.

`prerequisites` is a list of badge shortnames that are required to earn the badge.

`issuer` and `program` are the issuer and program the badge belongs to, if any.
*Not sure if these should just be shortname, fleshed out by subsequent API calls?*

`tags` is a list of the badge's tags.

`rubric` is the badge's evaluation rubric, if one has been defined.
*It's not 100% clear to me that this belongs here if OpenBadger doesn't know about assessment.
It's the rubric in whatever format Aestimia needs.*

## GET `/v2/badge/<shortname>`
Get information about a single badge.

### Example
This endpoint returns `200 OK`:

```json
{
  "status": "ok",
  "badge": {
    "name": "First Login",
    "description": "Like a champion, you logged in, vanquishing all privacy policies and terms of service in your path.",
    "criteria": "Can log into a site that uses Persona for authentication.",
    "image": "https://wiki.mozilla.org/images/b/bb/Merit-badge.png",
    "behaviors": [
      { "name": "logged-in", "score": 1 }
    ],
    "prerequisites": ["some-other-badge"],
    "issuer": {
      "shortname": "some-org",
      "name": "Some Organization",
      "url": "http://some.org"
    },
    "program": {
      "shortname": "some-org-p1",
      "name": "My Program",
      "url": "http://some.org/p1"
    },
    "tags": ["13-18", "S", "T", "online"],
    "rubric": { ... }
  }
}
```

Same data as above, for a single badge.

## GET `/v1/user`
Get information on a user's behavior and badge information.

This is needed by Webmaker Applications to display information about earned badges to users. Requires user authorization; users other than `email` cannot access this endpoint.

### Parameters
* **auth**: The JWT corresponding to the user making the request.
* **email**: The email of the relevant user.

### Example
This endpoint returns `200 OK`:

```json
{
  "status": "ok",
  "behaviors": {
    "logged-in": 5
  },
  "badges": {
    "first-login": {
      "issuedOn": 1344816000,
      "assertionUrl": "https://clopenbadger.webmaker.org/afjeo23",
      "isRead": false
    }
  }
}
```

## POST `/v2/user/mark-all-badges-as-read`
Mark all badges as read.

This is needed by Webmaker Applications. Requires user authorization; users other than `email` cannot access this endpoint.

### Parameters
* **auth**: The JWT corresponding to the user making the request.
* **email**: The email of the relevant user.

### Examples

This endpoint returns `200 OK`:

```json
{"status": "ok"}
```


## POST `/v2/user/behavior/<shortname>/credit`
Credit a user with a behavior.

This is needed by Webmaker Applications. Requires user authorization; users other than `email` cannot access this endpoint. Additionally, the claim `clopenbadger:creditBehaviors` must contain `<shortname>`.

### Parameters
* **auth**: The JWT corresponding to the user making the request.
* **email**: The email of the relevant user.

### Examples
If no badges are awarded, this endpoint returns `200 OK`:

```json
{
  "status": "ok",
  "progress": {
    "fancy-badge": {
      "name": "Fancy Badge",
      "description": "A real fancy badge",
      "image": "http://badges.webmaker.org/badge/image/fancy-badge.png",
      "remaining": {
        "link": 10,
        "comment": 14,
        "image": 4
      }
    },
    ...
}
```

Or, if badges are awarded, this endpoint returns `201 Created`:

```json
{
  "status": "awarded",
  "badges": {
    "first-login": {
      "issuedOn": 1344816000,
      "assertionUrl": "https://clopenbadger.webmaker.org/afjeo23",
      "isRead": false
    },
    ...
  },
  "progress": { ... }
}
```

## POST `/v2/user/badge/<shortname>/award`
Award a badge directly to a user.

### Request Parameters
* **auth**: The JWT corresponding to the user making the request.
* **email**: The email of the relevant user.


### Response Codes
* `201 Created`: New badge was awarded.
* `400 Bad Request`: Missing or invalid parameters.
* `409 Conflict`: User already has the badge.


### Response Parameters
* **status**: Status of the request. If the request is good, contains with the literal string `"ok"`. If the request is bad for any reason, contains the literal string `"error"`.
* **url**: URL for the badge assertion.



## GET `/v2/badge/<shortname>/claimcodes`
Get a list of claim codes for a specific badge class.

### Request Parameters
* **auth**: The JWT corresponding to the user making the request.
* **count** (optional): How many claim codes to retrieve. Defaults to 100. Set to 0 for unlimited.
* **page** (optional): Which page of results to retrieve. Note, this parameter only makes sense if **count** is set to a number lower than the total amount of claim codes. Defaults to 1.
* **unclaimed** (optional): If set to true, will only show unclaimed badges. Defaults to false.

### Response Codes
* `200 OK`: Everything's OK, claim codes should be returned.
* `404 Not Found`: Could not find a badge with that shortname.
* `400 Bad Request`: Missing or invalid parameters.

### Response Parameters
* **status**: Status of the request. If the request is good, contains with the literal string `"ok"`. If the request is bad for any reason, contains the literal string `"error"`.
* **claimUrl**: URL where a user can go to use the claim codes.
* **claimcodes**: Array of objects with the following properties:
  * **code**: The claim code
  * **claimed**: Boolean for whether it's claimed or not


## POST `/v2/badge/<shortname>/claimcodes`
Create new claimcodes for a badge.

### Request Parameters
* **claimcodes**: Array of claimcodes to add for a badge. Note that claimcodes must be universally unique across all badge classes, are not case sensitive, and any spaces in the name will be replaced with hypens.
* **strict** (optional): Boolean, don't allow for partial acceptance (if any claimcode is rejected, reject the whole batch).

### Response Codes
* `201 Created`: All claimcodes were successfully created.
* `202 Accepted`: Some claimcodes were accepted, but there was a problem accepting some others (likely due to a name conflict, as claimcodes must be universally unique). This will never be returned if `strict` is set to true.
* `400 Bad Request`: Missing or invalid parameters.
* `409 Conflict`: All of the claimcodes were rejected due to conflict.

### Response Parameters
* **status**: Status of the request. If the request is good, contains with the literal string `"ok"`. If some codes were accepted and others were rejected, the status will be `"mixed"`. If the request was totally bad for any reason, will return `"error"`.
* **claimUrl**: URL where a user can go to use the claim codes.
* **accepted**: Array of accepted codes.
* **rejected**: Array of rejected codes.

## POST `/v2/badge/<shortname>/claimcodes/random`
Create a random set of claimcodes for a badge. Claims will be in the form of `"<adverb>-<adjective>-<noun>"`.

### Request Parameters
* **count**: How many codes to generate. Maximum of 200.

### Response Codes
* `201 Created`: Claimcodes were created.
* `400 Bad Request`: Missing or invalid parameters.

### Response Parameters
* **status**: Status of the request. If the request is good, contains with the literal string `"ok"`. If the request was totally bad for any reason, will return `"error"`.
* **claimUrl**: URL where a user can go to use the claim codes.
* **accepted**: Array of accepted codes.
* **rejected**: Will be an empty array.

## POST `/v2/claim`
Claim a badge via claim code.

### Request Parameters
* **email**: The email address of the user to award the badge to.
* **code**: The claimcode of the badge to be awarded.

### Response Codes
* `200`: Claim code created, returns the assertion.
* `409`: Claim code has already been used.
* `404`: Unknown claim code.
* `400 Bad Request`: Missing or invalid parameters.
* `409`: User already has the badge.


## GET `/v2/user/recommendations`
Get a list of recommended "next badges" for a user to earn based on the badges that user has already earned.

### Request Parameters
* **email**: Email address for the user.

### Response Codes
* `200 OK`: Everything's good, should get back recommendations. Note that if there are no recommendations to give, the `badges` array will be empty.
* `404 Not Found`: The user with the specified email address could not be found.
* `400 Bad Request`: Missing or invalid parameters.


### Response Parameters
* **status**: Status of the request. If the request is good, contains with the literal string `"ok"`. If the request is bad for any reason, contains the literal string `"error"`.
* **badges**: Array of badge objects. Properties for each object are:
  * **url**: URL for the hosted JSON definition of the badge.
  * **name**: Name of the badge.
  * **description**: Description of the badge.
  * **image**: URL for the image of the badge.
  * **criteria**: URL for the criteria of the badge.
  * **issuer**: URL for the JSON file that describes the issuer.
  * **alignment**: Array of alignment objects (may be empty).
  * **tags**: Array of tags for the badge (may be empty).

## GET `/v2/issuers`
Get information about all existing issuers.

This is needed by the CSOL About page to show the organizations involved in the Chicago Summer of Learning.

### Example
```javascript
{
  "status": "ok",
  "issuers": {
    "some-chicago": { "name": "Some Chicago Org", "url": "www.somechicago.org" },
    "another-chicago": { "name": "Another Org", "url": "www.another.org" }
  }
}
```

## GET `/v2/programs`
Get information about all existing programs.

### Filters
If specified, results should only include entries where the entry value matches or includes the filter value.

  * `issuer` - issuer shortname
  * `tags` - list of tags the entry must have all of\*\*

\*\* _This assumes CSOL filters like category, age range, badge type, etc. will all be tags within OpenBadger, rather than building more CSOL-specific data attributes into it. Perhaps [machine tags]!_

### Example
```javascript
{
  "status": "ok",
  "programs": {
    "prog-a": {
      "image": "http://some.org/program/image",
      "name": "My Program",
    },
    ...
  }
}
```

## GET `/v2/program/<shortname>`
Get information about a single program.

### Example
```javascript
{
  "status": "ok",
  "program": {
    "issuer": {
      "name": "Some Org",
      "url": "http://some.org"
    },
    "image": "http://some.org/program/image",
    "name": "My Program",
    "description": "In my program you do stuff.",
    "date": 1344816000,
    "url": "http://some.org/program.html"
    "earnable badges": {
      "foo-badge": {
        "name": "Foo Badge",
        "image": "http://some.org/program/foo-badge.png"
      },
      ...
    }
  }
}
```

  [Badgeville]: http://www.badgeville.com/
  [Thimble]: https://github.com/mozilla/webpagemaker
  [Popcorn Maker]: https://github.com/mozilla/butter
  [JWT]: http://tools.ietf.org/html/draft-ietf-oauth-json-web-token-03
  [RFC 3339]: http://tools.ietf.org/html/rfc3339
  [Example JWT]: http://tools.ietf.org/id/draft-ietf-oauth-json-web-token-03.html#rfc.section.3.1
  [CSOL]: http://chicagosummeroflearning.org
  [machine tags]: http://tagaholic.me/2009/03/26/what-are-machine-tags.html
