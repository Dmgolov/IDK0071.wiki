### XSS  
  * Username and email can be used for XSS attack, although for some reason aurelia did not recognize script tags.  
  * Non-closed html tags break lobby page - not showing other players and lobby id is missing.  
  * Double quote marks result in empty username.  
### SQL-injection   
  * SQL queries do not seem to break application.
  * Drop table queries for username and email did not delete table from database
  * Login can be a weak spot, if password will be used in query, although right now password is not used in sql query, so it is still required to know actual user password.
