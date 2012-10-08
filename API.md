# API

#  Summary

* POST `/v1/credit`
* GET `/v1/badge`
* GET `/v1/badge/<shortname>`
* PUT `/v1/badge/<shortname>`
* DELETE `/v1/badge/<shortname>`
* GET `/v1/behavior`
* GET `/v1/behavior/<shortname>`
* PUT `/v1/behavior/<shortname>`
* DELETE `/v1/behavior/<shortname>`
* GET `/v1/user/<email>`
* PUT `/v1/user/<email>`
* DELETE `/v1/user/<email>`
* POST `/v1/user/<email>/mark-all-badges-as-read`
* POST `/v1/user/<email>/behavior/<shortname>/credit`
  
# Endpoints

## GET `/v1/badge`

Get a list of the shortnames of all existing badge classes.

### Example
```json
{
  "badges": ["FIRST_LOGIN", "HYPERLINKER", "HTML_DOCUMENTER", "PUBLISHER"]
}
```

## GET `/v1/badge/<shortname>`

Get information on the given badge class.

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

## GET `/v1/behavior`

Get a list of the shortnames of all existing behavior types.

### Example
```json
{
  "behaviors": ["LOGGED_IN", "HYPERLINK", "HTML_COMMENT", "PUBLISHED"]
}
```

## GET `/v1/behavior/<shortname>`

Get information on the given behavior type.

### Example
```json
{
  "description": "Number of times the user has logged in.",
}
```

## GET `/v1/user/<email>`

Get information on a user's behavior and badge information.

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

## POST `/v1/user/<email>/behavior/<shortname>/credit`

Credit a user with a behavior.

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
