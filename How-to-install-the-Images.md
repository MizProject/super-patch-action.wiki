You found what ROM you wanted but don't know how to install it?

Here is the instruction how to do so!

## Requirements:

- Odin 3 (Windows) (You can use one on Samfw or check XDA)
- Odin4 (Linux) (Check XDA or Arch user Repository)
- 7zip (Windows)
- Ark (Linux) or basically any archive manager on linux


## Using Odin on windows

1. Download the file you wanted to install

2. As you finish downloading it, extract the super.img from that file

3. Recompress the extracted super.img to a tar only file

4. Open Odin.exe, put the compressed super.img file as tar only file to AP slot

5. Check Options, check nand wipe to purge userdata

6. Flash

7. it will bootloop twice, then if you are managed to enter recovery, factory reset the userdata and reboot

But if you are using TWRP, go to Wipe, check data, advanced, change filesystem to ext4, after that change to f2fs, then reboot


## Odin on Linux

1. Download the file

2. Extract the file to super.img

3. go command line, run

```sh
odin4 -e -a super.img # if odin4 is installed to /usr/bin
```

Meaning:

`-e` : erase /userdata

`-a` : flash to ap

4. it will bootloop twice, then if you are managed to enter recovery, factory reset the userdata and reboot

But if you are using TWRP, go to Wipe, check data, advanced, change filesystem to ext4, after that change to f2fs, then reboot
