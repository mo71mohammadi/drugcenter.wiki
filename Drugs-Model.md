### GetAll
Method: POST
body: {"size":2,"page": 20, ...}
http://45.92.95.69:5000/api/drugs/getAll

### Delete
Method: POST
body: {"_id":""}
http://45.92.95.69:5000/api/drugs/delete

### Update
Method: POST
body: {...}
http://45.92.95.69:5000/api/drugs/update


### Export
Method: POST
body: {...}
http://45.92.95.69:5000/api/drugs/export

### Import
Method: POST
headers: {"content-type": "multipart/form-data"}
file: name: drugs
http://45.92.95.69:5000/api/drugs/export
***

### Price
Method: POST
body: {"size":2,"page": 20}
http://45.92.95.69:5000/api/drugs/price

### getPrice
Method: GET
http://45.92.95.69:5000/api/drugs/getPrice

### updatePrice
Method: POST
http://45.92.95.69:5000/api/drugs/updatePrice


***
### Interaction
Method: POST
body: {"size":2,"page": 20}
http://45.92.95.69:5000/api/drugs/interaction


***
### ATC
Method: POST
body: {"size":2,"page": 20}
http://45.92.95.69:5000/api/drugs/atc
