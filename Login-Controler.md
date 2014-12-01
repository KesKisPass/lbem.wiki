## Login Controler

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
field* | String | *: the name of each required field

type | returns
:--- | :---
JSON String | `{ "succes" => true/false , "text" => "" }`
