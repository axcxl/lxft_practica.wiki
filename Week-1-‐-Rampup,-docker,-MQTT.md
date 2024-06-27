**Goal:**
* ramp-up, read and get familiar with what technologies we will use
* Alexia - prepare docker with MQTT server
* Vlad - prepare C Development environment for boards
* Andrei - prepare git repo to push all code

**Results at the end of the week (4th of July):**
* GIT repo prepared and everyone has access
* Dockerfile for running MQTT server + readme with instructions
* Running C Development environment and IDE for board, needed files pushed to repo +  readme with intstructions
* everything commit-ed to repo
* everything documented to readmes!

***


## 1. MQTT server goal:
- https://github.com/eclipse/mosquitto -> MQTT server
- install instrucitons are here: https://mosquitto.org/download/ -> need to put these in a Dockerfile
- once docker is up and running (think of it as a server running in the VM besides the current Linux), you can test it by installing "mosquitto-clients" in the Linux VM and using the instrucitons in "Quick start"
- document commands required to build/start docker to readme!

## 2. C Development environment
- recommandation is to use VSCode as IDE
- there are two options: 
	- (preffered, start with this) create a config for vscode so it starts a Docker container for development, like this https://gist.github.com/bwrrp/dc2fe8926dfe8860da21cb87ba91aeaa
	- create Dockerfile that installs VSCode and all plugins, might be a bit complicated
- end goal is to run a blink example from the GUI with the board attached. The example should be already present in the IDE and this will show that everything works ok and we can start development :)
- document all instructions to readme (including installing vscode)!

## Tips:
- follow guides and run the steps in the VM directly, write down what steps you used
- once everything is working in the VM, start reading on Docker and work on the Dockerfile
- think of the Dockerfile as a script to setup everything for you; it will be way easier to write if you took the steps in the VM first and kept track of what you did
- any errors -> try to understand, google, then ask for help

# Resources

ESP32 dev env:
* https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html
* https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/linux-macos-setup.html
* https://marketplace.visualstudio.com/items?itemName=espressif.esp-idf-extension
* https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/tools/idf-docker-image.html
* https://gist.github.com/bwrrp/dc2fe8926dfe8860da21cb87ba91aeaa
* https://github.com/espressif/vscode-esp-idf-extension/blob/master/docs/tutorial/using-docker-container.md

Docker resources:
* https://docs.docker.com/engine/install/ubuntu/
* (IGNORE THIS FOR NOW) https://github.com/axcxl/recipes.docker/tree/main/ESP_developer -> I actually did this for Arduino a while ago, can use as a starting point, runs the IDE in docker. In the process of updating it to work after 4 years ☺

MQTT (protocol that will be used for communication between boards and server):
* https://mqtt.org/
* https://aws.amazon.com/what-is/mqtt/

Resources for HW:
* https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware -> check documents section on page