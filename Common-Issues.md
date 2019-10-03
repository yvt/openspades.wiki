This page lists OpenSpades most common issues.

**Index:**
 * [Errors](#errors):
   * [Unable to open OpenSpades on macOS](#unable-to-open-openspades-on-macos)
   * [Bad allocation](#bad-allocation)
 * [Incorrect behavior](#incorrect-behavior):
   * [Some keys don't work in-game (Linux)](#some-keys-don-t-work-in-game-linux)
 * [Graphics](#graphics):
   * [Screen is off center](#screen-is-off-center)
 * [Installation](#installation):
   * [`libpng12.so.0: undefined symbol: _png_set_longjmp_fn` (Linux)](#libpng12so0-undefined-symbol-_png_set_longjmp_fn)
 * [Performance](#performance):
   * [Drastic reduction in frame-rate while firing SMG](#drastic-reduction-in-frame-rate-while-firing-smg)
   * [Terrible performance during a few minutes after launch](#terrible-performance-during-a-few-minutes-after-launch)

## Errors
### Unable to open OpenSpades on macOS
Due to recent changes in the security system of Mac OS X, you might see the message that says "it can't opened because it is from an unidentified developer" when you try to launch OpenSpades by double clicking the application icon. This can be circumvented by right-clicking the icon, and then clicking "Open".

<img width="439" alt="screen shot 2016-07-14 at 4 44 42 pm" src="https://cloud.githubusercontent.com/assets/5253988/16831944/d337410e-49e2-11e6-94aa-69fd9c6df2c3.png">

Another option will pop up. Click "Open" to launch OpenSpades.

<img width="532" alt="screen shot 2016-07-14 at 4 44 54 pm" src="https://cloud.githubusercontent.com/assets/5253988/16831952/db3008be-49e2-11e6-8a9d-a6911d88a475.png">

### Bad allocation
Bad allocation errors occur when OpenSpades is unable to reserve enough memory for itself.

![image of bad allocation error on Windows](https://user-images.githubusercontent.com/4926869/29983056-7f8036ea-8f2a-11e7-98ce-b1ff3f34a9a0.png)

This usually happens if you have too many programs open or your system has insufficient memory to load OpenSpades.

Moving `font-unifont.pak` out of the `Resource` folder (or simply deleting it) might solve this problem, but some special characters will be no longer visible after doing that.

## Incorrect behavior
### Some keys don't work in-game (Linux)
If some of your keys don't work in-game, please close OpenSpades and relaunch it with the *English (US)* keyboard layout.

See also: [#559](https://github.com/yvt/openspades/issues/559)

## Graphics
### Screen is off center

This problem might be caused by HiDPI scaling of a modern version of Windows.
Right click `OpenSpades.exe`, go to `Properties`, and click the `Compatibility` tab, in which you can find the checkbox to disable the HiDPI scaling.

## Installation
### `libpng12.so.0: undefined symbol: _png_set_longjmp_fn` 
Compile SDL2_image with `--disable-png-shared` and the problem should be solved. 

e.g.
```bash
./configure --disable-png-shared && make && sudo make install
```
See also: [#252](https://github.com/yvt/openspades/issues/252)

## Performance
### Drastic reduction in frame-rate while firing SMG
 - `/r_cameraBlur 0` or disable Post-Effects → Custom → Camera Blur.
 - Disable "Hit Detection Debugger", which takes screenshot every time you fire a weapon.
### Terrible performance during a few minutes after launch
 - Disable [[Global illumination|Global-illumination]]
 - Known afected GPUs: Intel Graphics 500, ATI Radeon HD 5450, Radeon R7 250x
 - See also: See also: [#34](https://github.com/yvt/openspades/issues/34)