Kirjastojen asennus 
1. pip install opencv
2. pip install numpy scipy imutils
3. muiden tarpeellisten kirjastoiden asennus, jos ohjelman ajaessa tulee ongelmia

Tiedostojen lataaminen Githubista

Scriptin luominen
nano /home/pi/boottaus.sh
Kirjoita tiedostoon:
#!/bin/bash
cd /home/pi/people-counting-opencv
python3 people_counter_mqtt.py --prototxt mobilenet_ssd/MobileNetSSD_deploy.prototxt --model mobilenet_ssd/MobileNetSSD_deploy.caffemodel

Terminaalin avaus startupissa ja autoexec ohjelma
1. sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
2. Lisää tiedostoon "@lxterminal" jo olemassa olevan @xcscreensaver:n yläpuolelle
3. nano /home/pi/.bashrc
4. Lisää tiedoston alimmalle riville "echo running at boot" ja seuraavalle riville "sh /home/pi/boottaus.sh"

