Summary
* [Retrieve form to create new user](/KesKisPass/lbem/wiki/Login-Controler#retrieve-the-form-to-create-a-new-user)
* [Create new user](https://github.com/KesKisPass/lbem/wiki/Login-Controler#create-a-new-user)


***


### Retrieve the form to create a new user
<pre><strong>GET</strong> /login/create/form</pre>
params | type | description
:--- | :--- | :---
 | | 

type | returns
:--- | :---
JSON String | `{ "fields" => [ "", ... ] }`

### Create a new user
<pre><strong>POST</strong> /login/create</pre>
params | type | description
:--- | :--- | :---
field* | String | the value for field*

type | returns
:--- | :---
JSON String | `{ "succes" => true/false , "text" => "" }`
