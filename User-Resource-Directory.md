## Description
This directory is used to store _user-specific_ files.

![](https://openspadesmedia.yvt.jp/ui-screenshots/0.1.0/RevealConfigFolder.png)

It can be accessed either via [[Startup Window]] _"General"_ tab or one of the locations below.

## Location
| Operating system | Location                                             |
| ---------------- | ---------------------------------------------------- | 
| Windows          | `%APPDATA%\OpenSpades\Resources`                     |                 
| OS X             | `~/Library/Application Support/OpenSpades/Resources` |  
| GNU/Linux        | `$XDG_DATA_HOME/openspades/Resources`                |

This directory is guaranteed to be owned and writable by a user.

## Structure
This is the *(incomplete)* structure of the User Resource Directory, as of 0.1.0:

| File/Folder             | Description                                   | Additional Information         |
|-------------------------|-----------------------------------------------|--------------------------------|
| `SystemMessages.log`    | Log file from the last instance of OpenSpades | Used for debugging purposes    |
| `SPConfig.cfg`          | File where OpenSpades stores all settings     | See also: [[Config Variables]] |
| `favorite_servers.json` | Contains all the user favorite servers        | See also: [[Server Browser]]   |
| **`NetLogs/`**          | Directory used to store NetLogs               | See also: [[NetLogs]]          | 
| **`HitTestDebugger/`**  | Output of hit test debugger                   | See also: [[Hit Detection Debugger]] |                                              

**NOTE:** This page is still in a *work-in-progress* state, containing incomplete information.