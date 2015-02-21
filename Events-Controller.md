### Summary

I. [Global](/KesKisPass/lbem/wiki/Events-Controller#global)
* [Retrieve events arround](/KesKisPass/lbem/wiki/Events-Controller#retrieve-events-arround)  

II. [Intended to users](/KesKisPass/lbem/wiki/Events-Controller#intended-to-users)
* [Retrieve events of a user](/KesKisPass/lbem/wiki/Events-Controller#retrieve-events-of-a-user)
* [Retrieve form to create an event](/KesKisPass/lbem/wiki/Events-Controller#retrieve-a-form-to-let-the-user-create-a-new-event)
* [Create a new event](/KesKisPass/lbem/wiki/Events-Controller#make-a-user-create-a-new-event)
* [Delete an event](/KesKisPass/lbem/wiki/Events-Controller#delete-an-event-of-a-user)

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
