Frontend:
---------
- 21.02.2018 Problem with aurelia and different css files for every view (css is written to header on view load, but not unloaded on page leaving. So css styles are overriding each other and because of it view is not depicted correctlt).  
- 22.02.2018 Problem with loading css files to html head and not unloading them was solved with replacing all css to one file and changing css classes name according to html files names in which css classes should work. Next step is to optimize html and css to avoid repetitions.  
- 23.02.2018 Was made lobby.html file optimization for avoiding elements repetition in tables and also in styles.css file was changes order of classes according to html files structure.  
- 24.02.2018 Now attributes increase and decrease buttons are properly working; Disabling ready buttons of other players for authenticated player; Is created function for putting player game info into json string.