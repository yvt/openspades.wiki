Prior to 0.0.10
--------------

1. OpenSpades first searches non-compressed files which are put directly in the global `Resources` directory that is located near the executable file.
2. Next, OpenSpades searches non-compressed files which are put directly in the user-specific `Resources` directory (in Windows, `%APPDATA%\OpenSpades\Resources`).
3. And then OpenSpades searches every pak files whose file name looks like `pak0123456789.pak`, in the order of the number. Pak files are detected using the method of the step one and two.
4. Finally OpenSpades searches every pak files whose file name _doesn't_ look like `pak0123456789.pak`, in alphabetic order.
5. OpenSpades raises an error in case it cannot find the required file using the above methods.

This behavior is actually a bug and causes several problems.

Starting from 0.0.10
-------------------

1. Next, OpenSpades searches non-compressed files which are put directly in the user-specific `Resources` directory (in Windows, `%APPDATA%\OpenSpades\Resources`).
2. OpenSpades first searches non-compressed files which are put directly in the global `Resources` directory that is located near the executable file.
3. And then OpenSpades searches every pak files whose file name _doesn't_ look like `pak0123456789.pak`, in alphabetic order. Pak files are detected using the method of the step one and two.
4. Finally OpenSpades searches every pak files whose file name looks like `pak0123456789.pak`, in the _reverse_ order of the number.
5. OpenSpades raises an error in case it cannot find the required file using the above methods.

In this way,

* Users can override the standard behavior just by copying `something.pak` into the `Resources` directory.
* Patching the official package becomes easier by using the next index number (ex. `pak010-0.14.0-patch.pak`, `pak011-0.14.1-patch.pak`).

Formats
-------

Currently OpenSpades uses the ZIP format for pak files, but other formats might be supported in the near future.
