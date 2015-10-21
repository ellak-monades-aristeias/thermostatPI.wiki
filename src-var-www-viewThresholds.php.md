# File https://github.com/ellak-monades-aristeias/thermostatPI/blob/master/src/var/www/viewThresholds.php

This is the main configuration area. In this page the user can set the thresholds.

At first it check if the username and the password are correct. If they are not, it displays a message that the user must login.

Afterwards, it shows the input fields that the user can use in order to create a new threshold for a specific time.

It also shows the thresholds that have already been given and a schedule of the hours of each day of the week that the thermostat will be activated.

If the thresholds are not give for a specific time, then the thermostat will not be activated.

This file also provides handles the action when a new threshold is given by the user, or a threshold is deleted.