# Temporary fix for GPU Crash
This is a common error in PS Vita 1000 (Fat). Here is how it looks:
![Image](https://preview.redd.it/help-my-ps-vita-always-says-gpu-driver-detects-gpu-crash-v0-h8qx4iwpw41a1.jpg?width=1080&crop=smart&auto=webp&s=5b59cbdee4e8d2e5247869461b941ec8f1cfdc3e)

This happens because of various reasons, as pointed on [this post](https://www.reddit.com/r/VitaPiracy/comments/z021j0/help_my_ps_vita_always_says_gpu_driver_detects/). 

## Defective SD2Vita adapter
You can replace the SD2Vita adapter. If you're unsure, replace the SD card as well.

## Limiting PS Vita power input
This remove the NoPowerLimits and PSVshell plugins, which overclock the device.

On VitaShell, go to ur0:tai. Find the file `config.txt` and open it. Find and remove these two lines:

`#ur0:tai/NoPowerLimits.skprx`

`#ur0:tai/psvshell.skprx`

Save and reboot the device. That should do the job. You may remove the plugins' file if you want.

## Replacing the motherboard
You can find replacement parts on AliExpress for less than $40. But with that you may be able to get a new 2000 model.

# Payload not working