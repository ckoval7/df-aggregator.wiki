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
In order for this to work correctly, you'll need to connect a USB GPS to the same
computer the KerberosSDR software is running on. As part of the install process
for the Extended XML KSDR software, you should have also installed a piece of
software called "gpsd" as well as a Python library called "gpsd-py3".

You'll need to edit the LAT, LON, and HEADING values in the KSDR `run.sh` file
to say "gpsd". The applicable section of the file should look like this when
you're all done:
```
STATION_ID="MyStation" #Choose a good name for your station.
LAT="gpsd"
LON="gpsd"
HEADING="gpsd"
```
Once this step is complete, follow the normal procedure for configuring and calibrating
your KSDR. Once the DOA estimation is up and running you're ready to set up DFA.

## Starting DFA
Since DFA will be running on the same device as the KerberosSDR software, we'll
need to run DFA on a different port than the default. For this example, I'll be
using port 9000, however you can choose any port number between 1024 and 65535,
except for 8080 and 8081. Failing to change the port number may produce the following
error:
`Port 8080 seems to be in use. Please select another port or check if another instance of DFA is already running.`

We'll also run DFA on all network interfaces so we can log into the web interface
from other devices.

Start DFA with the following command:
`./df-aggregator.py -d newdatabasename.db --ip=0.0.0.0 --port=9000 -c 30`

Notice the `-c 30`. It's a good idea to set a higher minimum confidence value than
the default. This is a great way to reduce the amount of erroneous data collected
a keep the size of the database from getting out of control.

## Connecting to the Receiver
Now that DFA is running, it's time to open the web interface and connect to the
receiver. Just about any device with a modern web browser will work for connecting
to and configuring DFA. The map doesn't work so great on a cellphone screen, but
it works perfectly on a modern Android tablet or Chromebook. Of course there's
nothing stopping you from connecting a screen and a keyboard to the Raspberry Pi
you're running the KSDR on, but that doesn't seem like the most practical thing
to do in a vehicle.

Follow the standard procedure to add a receiver through the WebUI. Since the DFA
is running on the same computer as the KSDR software we can directly reference the
XML file rather than going though a URL. In the URL field, simply enter:
`/ram/DOA_value.html`

[[/images/singlerxmode/enter_file_name.png]]

Once you click save and the receive card populates, the next step is to mark the
receiver as mobile, then set it to "Single Receiver Mode".

[[/images/singlerxmode/click_edit.png]]

[[/images/singlerxmode/select_options.png]]

Finally we'll need to make sure the receiver is enabled. Make sure the power button
on the receiver card is not red, then ensure "Enable Receiver" is activated.

[[/images/singlerxmode/enable_receivers.png]]

That's it, you're ready to roll! Make sure the car is showing up in the correct
place on the map and that you can see a LOB.

[[/images/singlerxmode/tablet_screenshot.jpeg]]

## Using AOIs
Areas of Interest (AOIs) allow you to define regions of the map where you either
think the transmitter should be, or areas where you specifically know the transmitter
isn't located (Exclusion Areas). DFA provides an intuitive point and click interface
for defining those regions. You can either define them ahead of time, at any point in
the DFing process, or even not at all if you feel you have a clean data set.

### Exclusion Areas
Under Construction

### Areas of Interest
Under Construction
