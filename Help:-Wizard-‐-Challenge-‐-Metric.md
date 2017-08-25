This page lets you define the metric by which the score that will be displayed on the leaderboard will be calculated. The code is written in Python. <br>
Provide in the field "Name of the metric function" a function name that MATCHES the name of one of the functions in your python file. Other functions may be provided. <br>
The argument 'solution' contains the 'ground truth' of the values to be predicted (provided by the organizers), samples in lines, values in columns. <br>
The argument 'prediction' contains the corresponding predicted values (provided by the challenge participants). <br>