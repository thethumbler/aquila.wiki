# Before building
To build Aquila you'll to install a few packages.

Ubuntu: `sudo apt install texinfo grub-pc-bin xorriso`

Please edit this page to add instructions for other distros.

I'll assume you've cloned the repository and cd-ed into it.

# Dependencies
To build the dependencies do the following:
```
cd build-tools
bash build.sh
cd ..
```

# aquila.iso
Then to build aquila itself: `make -j $(nproc) aquila.iso`

That's it! :smile: You should now find aquila.iso in the project's root directory. Have fun!