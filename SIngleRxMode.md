# Using Single Receiver Mode
The single receiver mode of DFA provides a vehicle mounted DOA receiver the ability
to geo-locate one or more stationary transmitters. Tools such as "Areas of Interest"
and "Exclusion Areas" can reduce the amount of erroneous data, allowing you to narrow
in on the transmitter's position.

This guide assumes you'll be running DFA and the Extended XML KerberosSDR software
on the same computer. Generally that computer is a raspberry pi, however this
guide is not tailored to any specific hardware. This guide also assumes you completed
the install steps for both pieces of software and each component, hardware and
software, has been test and is working normally.

## Setting up KSDR
Under Construction

## Starting DFA
Since DFA will be running on the same device as the KerberosSDR software, we'll
need to run DFA on a different port than the default. For this example, I'll be
using port 9000, however you can choose any port number between 1024 and 65535,
except for 8080 and 8081. Failing to change the port number may produce the following
error: `Port 8080 seems to be in use. Please select another port or check if another instance of DFA is already running.`

We'll also run DFA on all network interfaces so we can log into the web interface
from other devices. The map doesn't work so great on a cellphone screen, but it
works perfectly on a modern Android tablet or Chromebook.

Start DFA with the following command:
`./df-aggregator.py -d newdatabasename.db --ip=0.0.0.0 --port=9000 -c 30`

## Connecting to the Receiver
Under Construction

Use `/ram/DOA_value.html` for the receiver URL.

## Using AOIs
Under Construction

### Exclusion Areas
Under Construction

### Areas of Interest
Under Construction
