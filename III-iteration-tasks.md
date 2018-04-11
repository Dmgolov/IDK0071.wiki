Frontend:
--------
* Adapt design for diffent browsers (8)
* Add to lobby page opportunity of setting initial game options (iterations number, map, max players number, playmode, nation points) before lobby creation on the server (8)
* Change browse map page for showing map using canvas with adaptive size like on game page instead of using image element with constant size (5)
* Show on map upload page information about sending map to server, and information about map itself, and possibility to add map name, which will be saved in database with map image (5)
* Add messages about registration status and invalid input values on sign up page (2)
* Add messages about invalid input values on sign in page (2)
* Add automatic user log out if token, which is saved in browser, is not matching with tokens, which are saved on server (2)
* Add maps sorting by user, who added this map, on browse map page (3)
* Show nation statistics (attributes info and nation population) on game page (3)
* Solve security problem with XSS injection (2)  

Backend:
--------
* Game balancing (adapt characteristics' multipliers values) (13)
* Adapt authorization system for using JWT tokens (3)
* Save maps (map name, username, file name, upload time, bytes array) into database (3)
* Send nation statistics (attributes info and nation population) to frontend (5)
* Send informative error log, if user send invalid input values on sign in and sign up (2) 
* Control users input for registration and login (special symbols, lenght, is duplicate) (1)
* Change autorization system for using spring security (13)
* Place application on the external server (using AWS) (5)
* Save match results and statistics (1)
* Sort map by user, who added this map (3)