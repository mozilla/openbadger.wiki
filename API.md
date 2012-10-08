# API

#  Summary

## Endpoints used by Webmaker Applications

* GET `/v1/badges`
* GET `/v1/badge/<shortname>`
* GET `/v1/user/<email>`
* POST `/v1/user/<email>/mark-all-badges-as-read`
* POST `/v1/user/<email>/behavior/<shortname>/credit`

## Endpoints used by administrative interfaces

* PUT `/v1/badge/<shortname>`
* DELETE `/v1/badge/<shortname>`
* GET `/v1/behaviors`
* GET `/v1/behavior/<shortname>`
* PUT `/v1/behavior/<shortname>`
* DELETE `/v1/behavior/<shortname>`
* PUT `/v1/user/<email>`
* DELETE `/v1/user/<email>`

# Endpoints

## GET `/v1/badges`

Get information about all existing badge classes.

This is needed by Webmaker Applications to show information about available badges to users.

### Example
```json
{
  "FIRST_LOGIN": {
    "name": "First Login",
    "description": "Like a champion, you logged in, vanquishing all privacy policies and terms of service in your path.",
    "criteria": "Can log into a site that uses Persona for authentication.",
    "image": "https://wiki.mozilla.org/images/b/bb/Merit-badge.png",
    "behavior": "LOGGED_IN",
    "score": "1"
  },
  ...
}
```

## GET `/v1/badge/<shortname>`

Get information on the given badge class.

This is needed by Webmaker Applications to show information about earned and available badges to users.

### Example
```json
{
  "name": "First Login",
  "description": "Like a champion, you logged in, vanquishing all privacy policies and terms of service in your path.",
  "criteria": "Can log into a site that uses Persona for authentication.",
  "image": "https://wiki.mozilla.org/images/b/bb/Merit-badge.png",
  "behavior": "LOGGED_IN",
  "score": "1"
}
```

## GET `/v1/behaviors`

Get information about all existing behavior types.

This is needed by administrative interfaces, though it might be needed by Webmaker Applications in the future.

### Example
```json
{
  "LOGGED_IN": {
    "description": "Number of times the user has logged in."
  },
  ...
}
```

## GET `/v1/behavior/<shortname>`

Get information on the given behavior type.

This is needed by administrative interfaces, though it might be needed by Webmaker Applications in the future.

### Example
```json
{
  "description": "Number of times the user has logged in.",
}
```

## GET `/v1/user/<email>`

Get information on a user's behavior and badge information.

This is needed by Webmaker Applications to display information about earned badges to users.

### Example
```json
{
  "behaviors": {
    "LOGGED_IN": 5
  },
  "badges": {
    "FIRST_LOGIN": {
      "issuedOn": 1344816000,
      "assertionUrl": "https://clopenbadger.org/afjeo23",
      "isRead": false
    }
  }
}
```

## POST `/v1/user/<email>/mark-all-badges-as-read`

Mark all badges as read.

This is needed by Webmaker Applications.

## POST `/v1/user/<email>/behavior/<shortname>/credit`

Credit a user with a behavior.

This is needed by Webmaker Applications.

### Examples

If no badges are awarded, this endpoint returns `200 OK`:

```json
{"status": "ok"}
```

Or, if badges are awarded, this endpoint returns `201 Created`:

```json
{ 
  "status": "awarded",
  "badge": {
    "assertionUrl": "https://clopenbadger.org/afjeo23",
    "shortname": "FIRST_LOGIN"
  }
}
```
