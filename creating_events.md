## `GET /api/events`
Gets all events.

### Returns:
* On HTTP 200: JSON data of all events is returned.


## `POST /api/events`
Creates an event.

### POST parameters:
* `name`: Optional.  String
* `description`: Optional.  String
* `date`: Optional.  Date
* `host`: Optional.  String
* `interested`: Optional.  Number
* `attending`: Optional.  Number
* `fb_event_id`: Optional.  String
* `location`: Optional.  String
* `photo_url`: Optional.  String

### Returns:
* On HTTP 200: The event was successfully edited with JSON message.
