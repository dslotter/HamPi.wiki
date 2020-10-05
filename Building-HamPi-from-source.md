1. Make sure you have an internet connection available to your Linux PC and Raspberry Pi.
2. Make sure you have Ansible version 2.8 or later installed on your Linux PC.
3. Download the Git repository to your local Linux PC:

`git clone https://github.com/dslotter/HamPi.git`

4. Populate HamPi/files directory with the SDRplay installer and JTDX (must be manually downloaded) as well as
 the ham radio wallpapers in HamPi/files/usr/share/rpd-wallpapers.

5. Download "Raspberry Pi OS (32-bit) with desktop and recommended software" from
 [https://www.raspberrypi.org/downloads/raspberry-pi-os/](https://www.raspberrypi.org/downloads/raspberry-pi-os/)

6. Take a fresh microSD card (or a SSD) and flash the downloaded Raspberry Pi OS (32-bit) with desktop
 and recommended software to it.
7. Create a SSH key and copy that SSH key using ssh-copy-id to the Raspberry Pi.

`ssh-keygen`

`ssh-copy-id pi@<ip_address>`

8. Edit the "hosts" file in the local copy of the HamPi Git Repo to point to the Raspberry Pi's IP address.
9. Run the BASH script, "run_HamPi_playbook". (At the completion of the Ansible run, the SSH key copied over in step 5 will be removed.)

`./run_HamPi_playbook`

When I created HamPi on a Raspberry Pi 4B with 4GB RAM using a fast broadband connection and heatsink/fan
 on the Pi and also using a microSD card, it took about six hours to create the build.
 Be patient, and regularly check in on the progress -- sometimes external websites, which the HamPi build
 is dependent on, go down.