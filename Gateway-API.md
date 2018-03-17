The Gateway presents a RESTful-ish API to interact with connected Harvesters.

## Format
The API uses basic HTTP Auth, where the username is the name of the desired harvester, and the password is the harvester access token.

Each POST request should have a JSON payload, of the form:
```json
{
   "message": "<content>"
}
```

## Endpoints
The following endpoints are currently supported:

### /display/url

Displays the given website onscreen, including data URLs. 

Ex.
```json
{
   "message": "http://website-to-display.com"
}
```


### /print/text

Prints out the given text.

Ex.
```json
{
   "message": "Beep boop, I'm a robot"
}
```