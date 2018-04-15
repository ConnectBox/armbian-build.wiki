To be used when [Preparing a release](https://github.com/ConnectBox/connectbox-pi/wiki/Preparing-a-release)

Most of this expands on the [Armbian docs for building an image](https://docs.armbian.com/Developer-Guide_Build-Preparation/) so go there if you get stuck, or ask @edwinsteele.

# Once off

1. `git clone git@github.com:ConnectBox/armbian-build.git`
2. Install Vagrant
3. Install the vagrant disk size plugin `vagrant plugin install vagrant-disksize`
4. Initialise the your build VM: `vagrant up`
5. Login to the VM with `vagrant ssh`
6. Clone the connectbox armbian build repo inside the VM: `git clone https://github.com/ConnectBox/armbian-build.git`  (https rather than ssh is deliberate)

# Each time
2. In the root of the repo, run `vagrant up` (only necessary if the VM isn’t already running)
3. Login to the machine with `vagrant ssh`
3. `cd armbian-build`
4. `git pull` to get the latest changes
5. `sudo ./compile.sh nanopineo`
6. wait while the components download and build (this may take a few hours depending on the speed of your machine and of your internet connection)



git tag … ; git push —tags
