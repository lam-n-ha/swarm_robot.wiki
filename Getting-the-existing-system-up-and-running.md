Welcome to the swarm_robot wiki!

# Getting the Pi to work
At the beginning of the project the Raspberry Pi that was supposed to act as the head of the system could not connect (ssh) to the Beaglebones, and could not connect to any wifi network.
After a reinstall of the Raspberry Pi OS and of the different libraries the Pi could ssh to the Beaglebones

# Getting the Camera to work
Both the existing test code (main.py and live_tag_read.py) and the main code (control.py) output a video feed and track the apriltags on the monitor

# Getting the Bots to work

## The Servos
The Servo motors were tested by rc_test_servos and confirmed to run good
## The Mavlink
The connection between the Pi and the Beaglebones were tested by rc_test_mavlink and running wireshark on the Pi
## The battery

