# API Set

## Incident

An incident is the main model in the LoudAm application (aggregate root). It captures a particular incident as reported by by a user. To post an incident to the backend, the following values will be sent:

1. title: A short title, 25 characters will suffice. The api can probably truncate instead of returning a bad response. The mobile and responsive web app should probably validate input.
1. description: A long description.
1. location: A GeoPoint. This will be sent from the client, a double longitude and latitude value.
1. files: Images, audio and videos that can be uploaded along with an incident. JPEG, PNG, mp3, webm, mp4
