## `GET /api/events/:event_id`
Gets specific event by Mongo id.

### Returns:
* On HTTP 200: JSON data of specific event is returned.

## `PUT /api/events/:event_id`
Edits an event specified by Mongo id.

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

## `DEL /api/events/:event_id`
Deletes an event specified by Mongo id.

### Returns:
* On HTTP 200: The event was successfully deleted with JSON message.
