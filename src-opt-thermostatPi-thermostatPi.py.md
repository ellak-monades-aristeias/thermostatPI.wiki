# File https://github.com/ellak-monades-aristeias/thermostatPI/blob/master/src/opt/thermostatPi/thermostatPi.py

This python file is the main file that is executed.

Each minute, it performs the following steps:

1. Read the lower and upper thresholds from the database for the current time.
2. Read the maximum consumption and the period for which this maximum consumption applies.
3. Calculate from the database which is the consumption of the thermostat for the specific period.
4. Read the temperatures from the two DHT22 sensors (inner and outer).
5. If the inner temperature is below the outer temperature, do not activate the heating system.
6. If the consumption is equal or above the maximum consumption, do not activate the heating system.
7. If the inner temperature is above the upper threshold, do not activate the heating system.
8. If the inner temperature is between the lower and upper threshold and immediately before was above the upper threshold, do not activate the heating system.
9. Else, activate the heating system.
