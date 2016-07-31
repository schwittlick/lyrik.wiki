* sudo apt-get install software-properties-common python-software-properties
* sudo apt-add-repository ppa:ubuntu-mate-dev/xenial-mate
* sudo apt-get install gnome-session-flashback
* installed NVidia 361.42 driver
* installed no-ip.com dyndns updater: https://www.noip.com/support/knowledgebase/installing-the-linux-dynamic-update-client-on-ubuntu/ (config file: /tmp/no-ip2.conf)
* access via 'ssh user@lyrik.ddns.net'
* installed byobu
* made everbody superuser (sudo su)
* sudo apt install ubuntu-restricted-extras
* installed monitorix http://xmodulo.com/web-based-lightweight-system-monitor-linux.html (as service, available: 192.168.2.31:8080/monitorix)
* globally mount data drive to /mnt/data/ (http://ubuntuhandbook.org/index.php/2014/07/mount-partitions-automatically-ubuntu-14-04/)
* installed virtualenv, virtualenvwrapper( sudo easy_install virtualenvwrapper, mkdir ~/.virtualenvs )
* autostart noip client: 
sudo touch /etc/init.d/noip2
sudo chmod 755 /etc/init.d/noip2
sudo update-rc.d noip2 defaults
### script into /etc/init.d/noip2
* installed cuda via sudo ./cuda_7.5.18_linux.run --override
* copied cudnn to /usr/local/cuda/lib64 & /usr/local/cuda/include
* installing caffe for 16.04: https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-or-15.10-Installation-Guide
* adjust the Makefile & downgrade protobuf to 2.5.0
* (source /home/gene/.virtualenvs/caffe/bin/activate) activate this virtualenv for running caffe stuff
* edit the .bashrc according to https://github.com/mrzl/MLDIY/wiki/.bashrc

# install torch

install Torch from [instructions](torch.ch/docs/getting-started.html#_).

    git clone https://github.com/torch/distro.git torch --recursive
    cd torch
    bash install-deps;
    ./install.sh
    source ~/.bashrc