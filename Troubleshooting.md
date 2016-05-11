NTP wasn't installing correctly, error "Sub-process /usr/bin/dpkg returned an error code (1)"<br>
Solution: Update and upgrade system, <br>
sudo rm /var/lib/dpkg/info/ntp.postinst<br>
sudo apt-get install --reinstall ntp<br>