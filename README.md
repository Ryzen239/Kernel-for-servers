Aggressive linux kernel config for high connection count servers, reverse proxies, load balancers, API gateways, and busy web servers.
These settings trade RAM for raw throughput. They are not sensible defaults for a general purpose machine or a laptop!!!!! Read the notes below before deploying.

Installation: 


1. Install the sysctl file


sudo cp 99-aggressive.conf /etc/sysctl.d/99-aggressive.conf


2. Set the conntrack hashtable size 


echo 'options nf_conntrack hashsize=6553600' | sudo tee /etc/modprobe.d/nf_conntrack.conf


3. Apply


sudo modprobe nf_conntrack
sudo sysctl --system  
sudo reboot


4. Then verify


sudo cat /sys/module/nf_conntrack/parameters/hashsize


should show 6553600


PLEASE NOTE THAT YOU NEED APPROX 16GB FREE RAM! 


nf_conntrack_max = 52428800 =  52.4M entries which is approx 16+ GB
