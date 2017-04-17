
***
1. check your kernel version, so you won't delete the in-use kernel image, running:**uname -r**\
2. run this command for a list of installed kernels:  **dpkg --list 'linux-image*'**\
3. delete the kernels you don't want/need anymore by running this:  ** sudo apt-get remove linux-image-VERSION**\
4. When you're done removing the older kernels, you can run this to remove ever packages you won't need anymore:  **sudo apt-get autoremove**\
5. finally you can run this to update grub kernel list:  **sudo update-grub**\