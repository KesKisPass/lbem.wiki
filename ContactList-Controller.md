### Summary

I. [Contact management](/KesKisPass/lbem/wiki/ContactList-Controller#Contact management)
* [Get contact list](/KesKisPass/lbem/wiki/ContactList-Controller#get-contact-list)
* [Invite contact](/KesKisPass/lbem/wiki/ContactList-Controller#invite-contact)
* [Delete contact](/KesKisPass/lbem/wiki/ContactList-Controller#delete-contact)  


II. [Pending management](/KesKisPass/lbem/wiki/Pendings-Controller#intended-to-users)
* [Get pending list](/KesKisPass/lbem/wiki/Pendings-Controller#get-pending-list)
* [Accept invitation](/KesKisPass/lbem/wiki/Pendings-Controller#accept-invitation)
* [Refuse invitation](/KesKisPass/lbem/wiki/Pendings-Controller#refuse-invitation)


***

## Contact management

### Get contact list
<pre><strong>GET</strong> /users/:user_id/contact_lists/ </pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.

type | returns
:--- | :---
JSON | `{"contacts":[]}`

### Invite contact
<pre><strong>POST</strong> /users/:user_id/contact_lists/contact/:nickname </pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.
`nickname` | String | Nickname of the target user.

type | returns
:--- | :---
JSON | `{}`


### Delete contact
<pre><strong>DELETE</strong> /users/:user_id/contact_lists/contact/:nickname </pre>

params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.
`nickname` | String | Nickname of the target user.

type | returns
:--- | :---
JSON | `{}`

## Pending management

### Get pending list
<pre><strong>GET</strong> /users/:user_id/contact_lists/pendings/ </pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.

type | returns
:--- | :---
JSON | `{"requesters":[],"requestees":[]}`

### Accept invitation
<pre><strong>GET</strong> /users/:user_id/contact_lists/pendings/:nickname </pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.
`nickname` | String | Nickname of the target user.

type | returns
:--- | :---
JSON | `{ }`

### Refuse invitation
<pre><strong>DELETE</strong> /users/:user_id/contact_lists/pendings/:nickname </pre>
params | type | description
:--- | :--- | :---
`user_id` | String | in route. The nickname of the user to look at.
`nickname` | String | Nickname of the target user.

type | returns
:--- | :---
JSON | `{ }`