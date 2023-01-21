I'm running through setting up a GCP instance with ROS and Gazebo configured.
Gazebo is fairly hungry during simulations, so it's best to have a GPU available.
Unfortunately, I'm going to be away from my desktop for some time, so I'll need to configure one in the cloud for my purposes.

## instructions

* Create a new 20.04 VM, with a n1-standard-4 and Tesla T4
* Run `gcloud compute config-ssh`
* Run as SSH host in vscode

```bash
sudo apt update

# https://cloud.google.com/compute/docs/gpus/install-grid-drivers
curl -O https://storage.googleapis.com/nvidia-drivers-us-public/GRID/vGPU15.0/NVIDIA-Linux-x86_64-525.60.13-grid.run
sudo bash NVIDIA-Linux-x86_64-525.60.13-grid.run

# locally, you might run the following instead
# sudo apt install nvidia-driver-525 nvidia-dkms-525

# choose lightdm as your default display manager
sudo apt install xfce4 xfce4-goodies xorg

sudo add-apt-repository ppa:flexiondotorg/nvtop

sudo apt install nvtop htop mesa-utils x11vnc

# configure vnc password
x11vnc -storepasswd

# configure nvidia xconfig
sudo nvidia-xconfig -a --allow-empty-initial-configuration --virtual=1440x900

# if you need to manually edit the xorg config
# sudo vim /etc/X11/xorg.conf

# https://askubuntu.com/a/530073
sudo systemctl restart lightdm

# create a script to start the vnc session
cat <<EOF > ~/start-vnc.sh
#!/usr/bin/env bash
xrandr -s 1440x900
x11vnc -rfbauth ~/.vnc/passwd -display :0 -forever -bg -repeat -nowf -o ~/.vnc/x11vnc.log -rfbport 5901 -geometry 1440x900
EOF

chmod +x ~/start-vnc.sh

# kill using `x11vnc -R stop`
```

The lightdm config is as follows:

```
# /etc/lightdm/lightdm.conf 
[Seat:*]
autologin-session=xfce
autologin-user=acmiy
autologin-user-timeout=0
```

In vscode, forward `5901` and use a VNC client (like tightVNC) to connect to localhost:5901.

Test out the GPU.
Run `glxgears`.
In a console, run `nvtop` or `nvidia-smi` and confirm GPU utilization.

## TODO

- write up more instructions for how to configure a VM from scratch on this project
- maybe build a packer image? ansible scripts? there should be in general an easy set of steps to get up and running, with a series of debugging steps to ensure that the environment works correctly.

## Links

- https://serverfault.com/questions/174003/how-can-opengl-graphics-be-displayed-remotely-using-vnc
- https://github.com/VirtualGL/virtualgl/issues/108
- https://virtualgl.org/Documentation/HeadlessNV
- https://omar2cloud.github.io/rasp/x11vnc/
- https://github.com/Syllo/nvtop
- https://learn.linksprite.com/pcduino/linux-applications/how-to-change-the-password-of-x11vnc/
- https://cloud.google.com/compute/docs/gpus/install-grid-drivers
- https://forums.developer.nvidia.com/t/how-to-configure-x-server-to-work-headless-as-well-with-any-monitor-connected/30610/4
- https://askubuntu.com/a/530073
- https://juckins.net/dokuwiki/doku.php?id=disable_screen_blanking
- https://raspberrypi.stackexchange.com/questions/752/how-do-i-prevent-the-screen-from-going-blank
- https://www.debugpoint.com/failed-to-start-lightdm/
- https://stackoverflow.com/questions/43022843/nvidia-nvml-driver-library-version-mismatch