NTP wasn't installing correctly, error "Sub-process /usr/bin/dpkg returned an error code (1)"
Solution: Update and upgrade system, 
sudo rm /var/lib/dpkg/info/ntp.postinst
sudo apt-get install --reinstall ntp