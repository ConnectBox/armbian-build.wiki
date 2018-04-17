To be used when [Preparing a release](https://github.com/ConnectBox/connectbox-pi/wiki/Preparing-a-release)

Most of this expands on the [Armbian docs for building an image](https://docs.armbian.com/Developer-Guide_Build-Preparation/) so go there if you get stuck, or ask @edwinsteele.

# Once off

1. `git clone git@github.com:ConnectBox/armbian-build.git`
2. Install Vagrant
3. Install the vagrant disk size plugin `vagrant plugin install vagrant-disksize`
4. Initialise the your build VM: `vagrant up`
5. Login to the VM with `vagrant ssh`
6. `cd armbian`
7. Switch the repo to point to the connectbox fork `sudo git remote set-url origin https://github.com/ConnectBox/armbian-build.git`  (https rather than ssh is deliberate)

# Each time
2. In the root of the repo, run `vagrant up` (only necessary if the VM isn’t already running)
3. Login to the machine with `vagrant ssh`
3. `cd armbian`
4. `sudo git pull` to get the latest changes
5. `sudo ./compile.sh connectbox-nanopineo` or `sudo ./compile.sh connectbox-opizeroplus2`
6. wait while the components download and build (this may take a few hours depending on the speed of your machine and of your internet connection)
7. The final image is in `/home/vagrant/armbian-build/output/images`. It will look something like `Armbian_5.41_Nanopineo_Ubuntu_xenial_next_4.14.34.img` with possibly different version numbers for Armbian and the kernel. Rename it by adding `-YYMMDD` to the end e.g. `Armbian_5.41_Nanopineo_Ubuntu_xenial_next_4.14.34-180416.img`. You can copy it to the host machine using the `/vagrant` mount point on the VM.
8. Compress the image: `7z a -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on <imagename>-<YYMMDD>.img.7z <imagename>-<YYMMDD>.img`
9. Tag the repository with a tag of the form `base-image-YYMMDD`. `git push —-tags`
10. Create a release in GitHub with the form `base-image-YYMMDD`
10. Upload the image into that release.



git tag … ; git push —tags