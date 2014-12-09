## Addresses

Production and staging servers are hosted in Heroku <3  
You can access them via addresses :  
- http://keskispass.herokuapp.com/  
- http://staging-keskispass.herokuapp.com/  

Upload your changes in heroku is realy simple. In our case, once your code uploaded, it deals itself with the migration, Gemfile update, etc.


## Straight forward

First of all, be sure to be logged :  
`$> heroku login`  
... and to be in the right folder :  
`$> cd KesKisPass/lbem/` 

Specify to which server you want to modify the executed code :  
`$> heroku git:remote -a keskispass` for the production server  
`$> heroku git:remote -a staging-keskispass` for the staging server  

You should now be able to push your modification like in any other git repository.  
Just mention that you aim heroku's git remote repository :  
`$> git push heroku master`  
In case of failure, refer to the next section.


## Upload your SSH key to Heroku

You can follow step by step [this] (https://devcenter.heroku.com/articles/keys#adding-keys-to-heroku) tutorial provided by Heroku.

