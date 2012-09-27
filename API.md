# API

#  Summary

* GET `/v1/badge`
* GET `/v1/badge/<name>`
* PUT `/v1/badge/<name>`
* GET `/v1/behavior`
* GET `/v1/behavior/<name>`
* PUT `/v1/behavior/<name>`
* GET `/v1/user/<email>`
* PUT `/v1/user/<email>`

# Endpoints

## GET `/v1/badge`

Get a list of all existing badge classes.

## GET `/v1/badge/<name>`

Get information on the given badge class.

### Example
```json
{
  "name": "First Login",
  "description": "Like a champion, you logged in, vanquishing all privacy policies and terms of service in your path.",
  "criteria": "Can log into a site that uses Persona for authentication.",
  "behavior": "LOGGED_IN",
  "score": "1"
}
```
