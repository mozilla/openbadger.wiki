# API

#  Summary

* GET `/v1/behaviors/credited`
* GET `/v1/badges/unread`
* GET `/v1/badges/earned`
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

# Endpoints

## GET `/v1/behaviors/credited`

Returns information about the scores for the behaviors that the user has been credited with.

### Parameters

* `user` - email address of the user

### Example

```json
{
    'LOGGED_IN': 1,
    'HYPERLINK': 2
}
```

## GET `/v1/badges/unread`

### Parameters

* `user` - email address of the user

### Example

```json
{
  "status": 'ok',
  "length": 3
}
```

## GET `/v1/badges/earned`

Get a list of earned badges for a user.

### Parameters

* `user` - email address of the user

### Example

```json
{
  "status": "ok",
  "length": 11,
  "badges": [
    {
      "assertionUrl": <url>,
      "assertion": <object>
    },
    ...
  ]
}
```

## POST `/v1/credit`

Credit a user with a behavior.

### Parameters

* `user` - email address of the user
* `behavior` - shortname of the behavior to credit

### Examples

If no badges are awarded, this endpoint returns `200 OK`:

```json
{ "status": "ok" }
```

Or, if badges are awarded, this endpoint returns `201 Created`:

```json
{ 
  "status": "awarded",
  "badge": {
    "assertionUrl": <url>,
    "assertion": <object>
  }
}
```

## GET `/v1/badge`

Get a list of the shortnames of all existing badge classes.

### Example
```json
["FIRST_LOGIN", "HYPERLINKER", "HTML_DOCUMENTER", "PUBLISHER"]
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
["LOGGED_IN", "HYPERLINK", "HTML_COMMENT", "PUBLISHED"]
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
      "issued_on": 1344816000
    }
  }
}
```
