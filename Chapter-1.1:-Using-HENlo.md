HENlo is an exploit chain which allows homebrews and pirated games to run. It works on every model of the Vita. 

This exploit is [semi-untethered (like in iOS jailbreaking)](https://en.wikipedia.org/wiki/IOS_jailbreaking#Semi-untethered), which means that you need to trigger the exploit every time you reboot the device.

Before attempting to do this, please read [this](https://vita.hacks.guide/using-henlo.html#required-reading) carefully since I won't elaborate this part. Also, you must read [this](https://github.com/imchocomint/1kwiki/wiki/Chapter-One-(1):-Hacking-the-device) if you haven't.

# Launching HENlo

Assumes that you have already set up the internet connection on your Vita, launch the web browser. Go to `http://jailbreak.psp2.dev`. Click on "Unlock my Vita", then "Unlock". 

If successful, your screen would look like this: 
![Image](https://user-images.githubusercontent.com/30833773/211209121-d036c67b-9ed3-444c-b4d2-5932ad5466e5.jpg "screen")

If not, see [Troubleshooting](https://github.com/imchocomint/1kwiki/wiki/Chapter-%CE%B1:-Troubleshooting).

# Installing HENkaku and VitaDeploy

HENkaku allows you to run unsigned apps, and VitaDeploy helps you to install homebrews, as well as CFW.

## Creating an internal memory card
* This section was made before vita.hacks.guide update their guide.

The Vita 1000 model does not have any kind of internal memory card like the 2000, but it shares the same internal memory chip. The device has [nearly 4GB](https://www.psdevwiki.com/vita/Storage) of internal memory, which could be used to create an internal memory card (similar to the 2000, but it came on default).

From the henlo-bootstrap screen above, use the down key to navigate to the second row "Install henkaku", then press the `x` button. Wait for some seconds, depends on the internet connection. Then navigate to the 3rd and 4th row and do the same.

The device will reboot. Trigger the exploit again. This time use the 2nd and 3rd row only. After success, navigate to "Exit". Launch VitaDeploy from the icon (not the "near" icon) to check first.

Go to "Settings" app, then choose "HENkaku Settings". Click on "Enable Unsafe Homebrew", then close the app.

Relaunch VitaDeploy. Choose "Miscellaneous", then "Create an internal memory card". Agree and wait for some seconds. Navigate to "Default 2xxx storage configuration" and press `x`. Wait for the device to reboot.

Remove all memory cards if you haven't. Open "Settings", then "Format" - "Restore this system". Agree to all the things it says. The device will reboot.

## Re-triggering the exploit

Complete the initial setup **(do not link PSN account)**. Re-trigger the exploit using above steps, but you only need to use the 2nd and 3rd row. Then choose "Exit". Go to "HENkaku Settings" and enable unsafe homebrews like you've done above.

Congratulation, you've succeeded in hacking your Vita 1000. But remember, this is just temporary, until...


