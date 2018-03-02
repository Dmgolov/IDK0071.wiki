Frontend:
---------
- 21.02.2018 Problem with aurelia and different css files for every view (css is written to header on view load, but not unloaded on page leaving. So css styles are overriding each other and because of it view is not depicted correctlt).  
imgret  
- 22.02.2018 Problem with loading css files to html head and not unloading them was solved with replacing all css to one file and changing css classes name according to html files names in which css classes should work. Next step is to optimize html and css to avoid repetitions.  
imgret  
- 23.02.2018 Was made lobby.html file optimization for avoiding elements repetition in tables and also in styles.css file was changes order of classes according to html files structure.  
imgret  
- 24.02.2018 Now attributes increase and decrease buttons are properly working; Disabling ready buttons of other players for authenticated player; Is created function for putting player game info into json string.  
imgret  
- 24.02.2018 On the ready state change (ready button click) data is sent to the server for further processing.  
imgret  
- 25.02.2018 Was made first version of the game map. Problem is connect the cell (person) with the map for correct rendering.  
dmgolo  
- 28.02.2018 Optimaze lobby and game js. Fixed problem with game map display.  
dmgolo

Backend:
--------
- 18.02.2018 Configured base for project backend. Created base classes for the following development.  
vasten
- 20.02.2018 Mostly implemented functionality for request handling.  
vasten
- 21.02.2018 Created functionality for game lobbies (creating new lobby, connecting to and leaving lobby, starting game from lobby). Request handling system connected to lobby system.  
vasten
- 24.02.2018 Partially connected backend and frontend. Some functions still require changes in how data is received/sent back.  
vasten
- 25.02.2018 Mostly implemented game logic. Issue with proper map updating.  
vasten
- 27.02.2018 Fixed issue with nations people state on a map not corresponding to the list of its people.  
vasten
- 28.02.2018 Have a problems with person moving on game map. Partially implement person move.  
dmgolo
- 02.03.2018 Added ability to set and change game mode. Implemented ability to act to person  
vasten