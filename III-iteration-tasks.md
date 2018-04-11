Frontend:
--------
* Adapt design for diffent browsers
* Add to lobby page opportunity of setting initial game options (iterations number, map, max players number, playmode, nation points) before lobby creation on the server
* Change browse map page for showing map using canvas with adaptive size like on game page instead of using image element with constant size
* Show on map upload page information about sending map to server, and information about map itself, and possibility to add map name, which will be saved in database with map image
* Add messages about registration status and invalid input values on sign up page
* Add messages about invalid input values on sign in page
* Add automatic user log out if token, which is saved in browser, is not matching with tokens, which are saved on server
* Add maps sorting by user, who added this map, on browse map page
* Show nation statistics (attributes info and nation population) on game page
Backend:
--------
* Game balancing (adapt characteristics' multipliers values)
* Adapt authorization system for using JWT tokens
* Save maps (map name, username, file name, upload time, bytes array) into database
* Send nation statistics (attributes info and nation population) to frontend
* Send informative error log, if user send invalid input values on sign in and sign up  
* Control users input for registration and login (special symbols, lenght, is duplicate)
* Change autorization system for using spring security
* Place application on the external server (using AWS)
* Save match results and statistics