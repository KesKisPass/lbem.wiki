### Summary
* [Retrieve form to create new user](/KesKisPass/lbem/wiki/Login-Controler#retrieve-the-form-to-create-a-new-user)
* [Create new user](https://github.com/KesKisPass/lbem/wiki/Login-Controler#create-a-new-user)
* [Retrieve form to authenticate](/KesKisPass/lbem/wiki/Login-Controler#retrieve-the-form-to-authenticate)
* [Authenticate](/KesKisPass/lbem/wiki/Login-Controler#authenticate)
* [Log out](/KesKisPass/lbem/wiki/Login-Controler#log-out)


***

## Global

### Retrieve events arround
<pre><strong>GET</strong> /events</pre>
params | type | description
:--- | :--- | :---
`latitude` | Float/String | the latitude of the point to search at.
`longitude` | Float/String | the longitude of the point to search at.
`range` | Float/String | the range to check in, expressed in km.

type | returns
:--- | :---
JSON | `{ "common"=>[ { "pubid"=>"", "title"=>"", "content"=>"", "latitude"=>4.2, "longitude"=>4.2, "author"=>{ "nickname"=>"" }, "date"=>{ "day"=>"yyyy-mm-dd", "time"=>"hh-mm-ss", "now"=>true } } ], "sponsored"=>[] }`

## Intended to users

### Retrieve events of a user
<pre><strong>GET</strong> /users/:user_id/events</pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at. 

type | returns
:--- | :---
JSON | `{ "common"=>[ { "pubid"=>"", "title"=>"", "content"=>"", "latitude"=>4.2, "longitude"=>4.2, "author"=>{ "nickname"=>"" }, "date"=>{ "day"=>"yyyy-mm-dd", "time"=>"hh-mm-ss", "now"=>true } } ] }` 
  
### Retrieve a form to let the user create a new event
<pre><strong>GET</strong> /users/:user_id/events/form</pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at. 

type | returns
:--- | :---
JSON | `{ "keys"=>[ "" ], "names"=>[] }` 
  
### Make a user create a new event
<pre><strong>POST</strong> /users/:user_id/events/form</pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at. 
`fields*` | String | key-value pair for fields required to complete form

type | returns
:--- | :---
|  

### Delete an event of a user
<pre><strong>DELETE</strong> /users/:user_id/events/:event_id</pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at. 
`event_id` | String | in route. The public id of the event to remove

type | returns
:--- | :---
|  
