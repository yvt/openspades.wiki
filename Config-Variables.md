# What are config variables?
Config variables, short for **Configuration Variables**, are all settings that OpenSpades uses.

Some of them may be not avaiable to change via GUI or break the game if changed incorrectly, that's why it's recommended to read this guide first before changing them.

## How to update config variables?
Config. Variables can be changed by 3 ways.

 * [[Startup Configuration Window]]'s "Advanced" tab
 * Anytime during gameplay, by typing `/VARIABLE_NAME VALUE` in the chat window 
   * This is an unsafe operation; some variables don't support run-time update and it might lead to an unexpected result or application crash
 * Directly editing the `SPConfig.cfg` file (not recommended)
   * See [[Directories]] to find it.

## How to reset all settings?

Currently, the only way to reset settings is to delete the config file `SPConfig.cfg`. This list shows common locations of the config file:

- `%APPDATA%\OpenSpades\Resources` in Windows
  - `C:\Users\yourusername\AppData\Roaming\OpenSpades\Resources` in Windows Vista and later
- `~/Library/Application Support/OpenSpades/Resources` in OS X
- `$XDG_DATA_HOME/openspades/Resources` in Linux

(excerpted from [[Directories]])

**Note:** There is also [an GitHub issue](https://github.com/yvt/openspades/issues/360) to provide a GUI for that in a next version. (maybe 0.1.0?)

## Trivia
Each advanced setting has a prefix, which is based on the *Quake 3 - Arena* settings scheme.
 * **r_:** **r**enderer related
 * **s_:** **s**ound related
 * **cg_:** **c**lient **g**ame logic related
 * **cl_:** OpenSpades **cl**ient related
 * **core_:** OpenSpades **core** code related

Source: [here](https://github.com/yvt/openspades/issues/454)

**Note**: cg_Minimap_* variables are weirdly mapped to uppercase on the first letter, for some reason.

## Variable list (0.1.0)

### `cg_centerMessage`

(stub)

### `cg_manualFocus` (0.0.13 and later)

Enables the realistic depth of field mode. Not suitable for the normal gameplay.

The default operation of this mode is autofocus. The focus can be controlled via mouse wheel. Press the mouse wheel to turn it back to autofocus.

### `cg_playerNames`

(not to be confused with `cg_playerName`)

(stub)

### `cg_smp`

When this is set to non-zero value, rendering is done in another thread through *SMP Renderer*. This might improve performance especially on multi-core system, but you might experience increased input latency.

SMP Renderer is somewhat instable, so use it at your own risk. It actually can be even slower on some systems.

### `core_numDispatchQueueThreads`

Controls the maximum number of parallelism for background tasks including:

* Environmental lighting (radiosity and ambient occlusion)
* Ragdoll physics
* Ocean water simulation
* Software rendering?

It accepts a non-zero integer or `auto`, which indicates (stub).

Defaults to `auto`. 

### `r_blitFramebuffer`

Uses `GL_EXT_framebuffer_blit` for possibly faster post-processing.

### `r_colorBits`

Not implemented

### `r_corpseLineCollision`

Enables more accurate ragdoll physics sacrificing some CPU time.

### `r_debugTiming`

(sub)

### `r_depthBits`

Not implemented

### `r_hdrAutoExposure`

(stub)

### `r_hdrGamma`

(stub)

### `r_highPrec`

- `0`: 24-bit color framebuffers are used as render targets.
- `1` (default): 30-bit color framebuffers are used as render targets for smoother gradients. Not supported by some older video cards. 

Ignored if `r_hdr` is not zero, in which case 48-bit FP color framebuffers are always used.

### `r_ignoreGLErrors`

Skips OpenGL error detection. Setting this to `1` may improve performance.

### `r_radiosity`

- `0`: Cheap ambient lighting.
- `1`: Enables global illumination (environmental lighting). Requires more than 256MB of VRAM.
- `2`: Enables global illumination with extra precision. Requires more than 512MB of VRAM.

### `r_shadowMapSize`

Specifies the size of shadow maps. Must be a power of two.
