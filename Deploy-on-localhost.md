### Step 1:

Make clone of WRIO-InternetOS from https://github.com/webRunes/WRIO-InternetOS

### Step 2:

Install all packages by $ npm install   command 

     * ## Windows (it`s work for me): 
            * ### subStep 1: [Download](https://www.python.org/download/releases/2.7/) and install Python 2.7 (NOT 3, it`s NOT supported). Make sure that you have a PYTHON environment variable, and it is set to drive:\path\to\python.exe not to a folder.
            * ### subStep 2: Install Microsoft Visual Studio 2013 Express for Windows Desktop.([Download](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx))
            * ### subStep 3: Download [x86](http://ftp.gnome.org/pub/gnome/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip) [x64](http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) GTK+ 2.x bundle. Unzip it to _C:\GTK\_.
            * ### subStep 4: run `npm install` command
### Step 3:

It will create file WRIO.js in WRIO-InternetOS folder.

### Step 4:

Create index html like view-source:http://webrunes.com/  in WRIO-InternetOS.

### Step 5:

In this file change path of WRIO.js file to local WRIO.js file which is created in step 3.

### Step 6:

Run this file .all done

## Note

Canvas not work properly on Windows so using any other OS.

### Further configurations

To use webrunes.com cookies need to change your C:\Windows\System32\drivers\etc\Hosts file.
  127.0.0.1      titter-test.webrunes.com
add upper line in hosts file.

all done  