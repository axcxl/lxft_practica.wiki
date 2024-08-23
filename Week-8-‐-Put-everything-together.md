Goal:
* time-boxed investigation (1d) on how to run code on different CPU cores
* combine Ethernet, MQTT and temperature sensor examples to get a functional system
* start working on repo in git
* fill-in the notebooks

# Time-boxed investigation (1d) on how to run code on different CPU cores
Idea is to separate the code reading the sensors from the code communicating to other devices. Since the device has two cores, we need to check if we can run a process on each core.

There are two things to investigate:
* how to run different code on each CPU core (can this be easily done?) -> backup: check if we can start multiple threads (keyworks: POSIX, pthreads)
* how to send data from one core to another and how to sync this
![dual_core](https://github.com/user-attachments/assets/77b9cc86-3c28-4a00-8ff1-fbfd820de131)


Keep this time-boxed to 1 day. If it proves too complicated, we will keep everything on one core.

# Combine everything to get a functional system

System diagram (in case everything runs on a single core):
![full_system](https://github.com/user-attachments/assets/2151b395-14ee-434b-a5c6-86d52f3e74f2)

Need to combine:
1. Ethernet stack for communication
-> first make sure you can get the Ethernet part up; secret is to set the power pin in the reset config option
2. Add MQTT client stack to send messages to the broker
-> add MQTT server IP, start sending messages with a fixed value and the topic you choose (see below)
-> find MQTT subscriber app on phone/VM to check that the server forwards the messages on the given topics
3. I2C communication to read temperature/humidity from sensor
-> final part, add I2C communication, read temp/humidity (check datasheet if you need to do any calculations with the values from the registers)
-> send information to topic, check it is received by subscribers, do this every 60 seconds
-> modify environment, check changes are seen (put sensor in the sun, put finger on sensor, blow on sensor, etc)

## MQTT
To get messages to the MQTT broker running in the VM:
* add NAT rule to virtualbox to send traffic from wireless/ethernet, TCP, port 1883 to the VM. Test this by running Wireshark inside the VM to see that you get the packets from the ESP board.
* if the NAT does not work properly, change VM network interface to bridged (either to ethernet, either to wireless). The VM will get its own IP address and should see every packet, no issues.

Each MQTT message needs a topic to which you publish (send data from sensors) or subscribe (receive data). You can choose how to set this topic, talk and decide on an approach:
* /temperature/sensor1, /temperature/sensor2, etc and /humidity/sensor1, /humidity/sensor2, etc
* /sensor1/temperature, /sensor1/humidity; /sensor2/temperature, ....

To test the MQTT part, you need an app that can subscribe to a topic (make sure you use the same you chose above, watch the case, topics are case-sensitive!), either inside the VM or on the phone (look on the play store; one example is MQTT Dash).

# GIT
* start using the repo
* commit often, commit a lot
* try to add a meaningful title/description to each commit
    * NO generic stuff: "fixed issue", "commit", "committing all the code", "push", etc
    * title summarizes what the commit is about; in the commit body you can go into more details (issue cause, solution, how it was found, etc)
    * hard to do, time consuming, but try to do it, it is a very useful and regarded skill in programming :)


