## Media API Call

**Media API Call**
* POST /api/media/upload

### POST `/api/media/upload`

#### Header
| Key       | Value Type    | Required     |
| ------------- |:-------| :--------|
| Authorization | string | mandatory |

#### Request Payload
Form Data

| Key       | Value Type    | Required     |
|-------------|:-------|:--------|
| file | file | optional |
| lng | string | optional |
| lat | string | optional |
| type | string | optional |
| status | string | optional |

#### Responses 
##### HTTP Status: 200.
Supported types: `application/json`. 


Example:.
```javascript
{
   data : {
    "status": "active",
    "createdOn": "Saturday, December 9, 2017 3:16 PM",
    "geoloc": {
      "lng": "-120.415705",
      "lat": "9.108748"
    },
    "type": "public",
    "user": "5a8e857900ae5e623b128c63",
    "_id": "5a8e8579357df2217d2153f1"
  },
  "message": "Uploading successful"
}
```

##### HTTP Status: 500.
Supported types: `application/json`. 

Example:.
```javascript
{
  data: {},
  "message": "Server error. Please try again",
  status: false
}
```

##### HTTP Status: 403.
Supported types: `application/json`. 

Example:.
```javascript
{
  data: {},
  "message": "Please login first and send authorization token"
}
```