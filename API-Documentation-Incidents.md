# API Set1: Incidents

### Add Incident

_**POST /api/incidents**_

An incident is the main model in the LoudAm application (aggregate root). It captures a particular incident as reported by by a user. To post an incident to the backend, the following values will be sent:```

1. title: A short title, 25 characters will suffice. The api can probably truncate instead of returning a bad response. The mobile and responsive web app should probably validate input.
1. description: A long description.
1. location: A GeoPoint. This will be sent from the client, a double longitude and latitude value.
1. tags: A set of related string tags that go along with an incident
1. files: Images, audio and videos that can be uploaded along with an incident. JPEG, PNG, mp3, webm, mp4

The new incident API will have an accepts header of multipart/form-data expected from the client as content type and will respond with an HTTP 202 accepted for a successful incident report. A sample client request will look like this:


```
POST  HTTP/1.1
Host: /api/incidents
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Cache-Control: no-cache

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="title"

Trailer fire on Otedola Bridge
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="description"

A raging trailer fire is happening on Otedola bridge as we speak. This spells a lot of trouble for everyone plying that route. Please inform authority and colleagues asap.
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="location"

6.627964, 3.364308
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="tags"

police, "fire service", lastma
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="image1"; filename="errorimage.jpg"
Content-Type: image/jpeg


------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="video1"; filename="w_fraa04.pdf"
Content-Type: application/pdf


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Get Incidents

_**GET /api/incidents**_
Return incidents from the API as a sequence of incidents.


### Get Incident

_**GET /api/incidents/:incidentId**_
Retrieve the details of a single incident.


### Add Comment

_**POST /api/incidents/40002/comments**_

Users can add comments to an existing incident. To add comments to an existing incident, the following fields will be captured.

1. description: A textual description of the comment.
1. geoopoint: The location of the person sending the comment if available.

If comments are to support posting of media as well, we'll be changing the accept header then. Currently this api will support simple application/json content type.

```
POST /api/incidents/40002/comments HTTP/1.1
Host: loudam.com
Auth: token 4893849384938493894839
Content-Type: application/json
Cache-Control: no-cache

{
	"comment": "I just saw with my eyes, cars burnining everywhere, this is hell in Lagos, save us Jah!",
	"geopoint": "6.4299514,3.4402126"
}
```
This will posted /api/incident/{incident-id} where incident id in this example is 40002


### Upvote and Downvote Incident

_**POST /api/incidents/:incidentId/upvote**_

_**POST /api/incidents/:incidentId/downvote**_

Users can upvote or downvote a reported incident. The server side will capture the time, user and location of the person making the upvote or downvote.

```
POST /api/incidents/:incidentId/upvote HTTP/1.1
Host: loudam.com
Auth: token 4893849384938493894839
Content-Type: application/json
Cache-Control: no-cache

{
	"geopoint": "6.4299514,3.4402126"
}
```

### Upvote and Downvote Comment



### Get Incidents

