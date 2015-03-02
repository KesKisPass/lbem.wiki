Summary
* [Retrieve form to create new user](/KesKisPass/lbem/wiki/Login-Controler#retrieve-the-form-to-create-a-new-user)
* [Create new user](https://github.com/KesKisPass/lbem/wiki/Login-Controler#create-a-new-user)
* [Retrieve form to authenticate](/KesKisPass/lbem/wiki/Login-Controler#retrieve-the-form-to-authenticate)
* [Authenticate](/KesKisPass/lbem/wiki/Login-Controler#authenticate-from_form)
* [Log out](/KesKisPass/lbem/wiki/Login-Controler#log-out)


***


### Retrieve the form to create a new user
<pre><strong>GET</strong> /login/create</pre>
params | type | description
:--- | :--- | :---
 | |  

type | returns
:--- | :---
JSON String | `{ "fields" => { "keys"=>["", ...], "names"=>["", ...] } }`  
  
i.e. :  
`{"fields":{"keys":["email","password"],"names":["Email","Password"]}}`  
I request from the user to provide fields "email" and "password".  


### Create a new user
<pre><strong>POST</strong> /login/create</pre>
params | type | description
:--- | :--- | :---
field* | String | the value for field*

type | returns
:--- | :---
|



### Retrieve the form to authenticate
<pre><strong>GET</strong> /login/check</pre>
params | type | description
:--- | :--- | :---
 | | 

type | returns
:--- | :---
JSON String | `{ "fields" => { "keys"=>["", ...], "names"=>["", ...] } }`


i.e. :  
`{"fields":{"keys":["email","password"],"names":["Email","Password"]}}`  
I request from the user to provide fields "email" and "password".  


### Authenticate from form
<pre><strong>POST</strong> /login/check</pre>
params | type | description
:--- | :--- | :---
field* | String | the value for field*

type | returns
:--- | :---
JSON String | `{ "token"=>"", "user" => {"nickname"=>"", "companies"=>[], "jobs"=>[] } }`  

### Authenticate from token  
<pre><strong>POST</strong> /login/check</pre>
params | type | description
:--- | :--- | :---
token | String | User's Token

The return value is the same as Authentification from form, except there is no "token" key/value pair provided.

### Log out
<pre><strong>DELETE</strong> /login</pre>
params | type | description
:--- | :--- | :---
 token | String | User's Token 

type | returns
:--- | :---
 | 


