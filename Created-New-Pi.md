started with Raspian Lite

installed and created python Virtual environment 



activated venv

source venv/bin/activate

pip install platformio

the following processes all env in the ini file

platformio run --target upload

pull all changes from the github repository

git pull

check the serial port for println activity

platformio device monitor

create local file called secret to store ssid etc

nano secrets.h

process to initialise new board

create new repository on git hub

clone new repo onto pi - this creates a new folder in platformid folder

e.g. git clone https://github.com/andrewcgaitskell/ESP32OTA_1.git

now initialise new board into the the cloned folder

platformio init --board esp32doit-devkit-v1

add all new files into git local git repo

git add .

git config --global user.email "andrew@gaitskel.com"

git config --global user.name "andrewcgaitskel"

Commit all new files

git commit -m "Add Initial Project"

Push all changes to github repo

git push origin master

Now create a main.cpp in a src folder on github

Pull the changes to the pi

git pull

Create a local secrets.h file to keep passwords local

Add secrets.h file to .gitignore file

If you need to delete a repo from the pi

rm -r ESP32OTA_1

