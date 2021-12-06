# How to use nndownload with the press of a button (almost)

This guide is the endpoint in my search for a way to download and close niconico tabs automatically and download them using nndownload.

### DISCLAIMER:
* This is both my first Javascript and my first Shell script. I normally program in R and sometimes Python.
* This was created in half a day.
* A browser extension would be more powerful, flexible and easier from the user perspective.
* It's tested only for the combination Windows 10/Firefox 94/Violentmonkey.
* English is not my native language.


## I found 4 options:
* **A)** Download a single video each time you press a button.
* **B)** Save links at user input and then manually download by batch. (B1 using External Application Button , B2 using a userscript)
* **C)** Save links at user input, semi-automatically download by batch and delete saved links automatically.
* **D)** Save links at user input, semi-automatically download by batch and delete saved links at user input.


### General prerequisites:
* Tested that using nndownload via cmd or nndownload.exe works.

## External Application Button prerequisites: (A/B1/C/D)
1. Install [External Application Button](https://add0n.com/external-application-button.html). (From now on called EAB)
2. Install its [native client](https://github.com/andy-portmen/native-client/releases).
   * [How to install the native client](https://add0n.com/external-application-button.html#faq7)
   * [Why does it need admin privilege? Can we not give it?](https://add0n.com/external-application-button.html#faq6)
3. Create a BAT file
   * Options A/C/D
        ```bat
        @echo off
        
        set string=%*
        
        REM the following lines depend on which commands you run in your CMD.
        REM %string:,= % are the links to download, after you need to write the nndownload options you use.
        cd C:\Users\AAAAA\Documents\AAAAA
        python nndownload.py %string:,= % -u email@domain.com
        ```
   * Option B
        ```bat
        @echo off
        
        REM replace EmptyFile.txt with the file name that you want.
        REM %~dp0 is the path of the bat file folder, you can change it to what you want.
        if not exist "%~dp0EmptyFile.txt" (copy NUL "%~dp0EmptyFile.txt")
        echo %1 >> "%~dp0EmptyFile.txt"
        exit
        ```

## Userscript prerequisites: (B2/C/D)

1. An extension that runs userscripts: Tampermonkey, Violentmonkey, Greasemonkey... (I'm using Violentmonkey)
2. Create a new userscript. In my case, I clicked on the toolbar button of Violentmonkey and pressed the symbol plus on the upper right corner of the popup window.
   * Inside the userscript put the code below, then save it
    ```javascript
    // ==UserScript==
    // @name          nndownload helper
    // @namespace     https://github.com/AlexAplin/nndownload
    // @description   Create list of link to download via nndownload
    // @include       *
    // @version       0.1
    // @grant window.close
    // @require       https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/1.3.8/FileSaver.min.js
    // ==/UserScript==
    
    // Parameters
    
    const close_tab = true

    var shortcut_in_use = [67, 'A', 't'] /* same as ['C', 'A', 'T']*/

    const type = "C";
    var shortcut_delete_queue = ['a', 65, 'C'] /* same as ['A', 'B', 'C'], valid only if type == "C"*/

    const name_file_to_download = "nicovideo links.txt";
    const clear_queue = true;
    var shortcut_download_queue = ['a', 's', 'd'] /* same as ['A', 'B', 'C'], valid only if type == "C"*/

    // Constants
    const regex = new RegExp("https?://(((ch|sp|www|seiga|live|cas)\.)((nicovideo\.jp/)(watch|mylist|user\/illust|user\/manga|user|comic|seiga|gate|article|channel|manga|illust))/|(nico\.ms)/)([a-zA-Z0-9-]+?)");
    const alias = {
    "": 0,
      "": 1,
      "": 2,
      "CANCEL": 3,
      "": 4,
      "": 5,
      "HELP": 6,
      "": 7,
      "BACK_SPACE": 8,
      "TAB": 9,
      "": 10,
      "": 11,
      "CLEAR": 12,
      "ENTER": 13,
      "ENTER_SPECIAL": 14,
      "": 15,
      "SHIFT": 16,
      "CONTROL": 17,
      "ALT": 18,
      "PAUSE": 19,
      "CAPS_LOCK": 20,
      "KANA": 21,
      "EISU": 22,
      "JUNJA": 23,
      "FINAL": 24,
      "HANJA": 25,
      "": 26,
      "ESCAPE": 27,
      "CONVERT": 28,
      "NONCONVERT": 29,
      "ACCEPT": 30,
      "MODECHANGE": 31,
      "SPACE": 32,
      "PAGE_UP": 33,
      "PAGE_DOWN": 34,
      "END": 35,
      "HOME": 36,
      "LEFT": 37,
      "UP": 38,
      "RIGHT": 39,
      "DOWN": 40,
      "SELECT": 41,
      "PRINT": 42,
      "EXECUTE": 43,
      "PRINTSCREEN": 44,
      "INSERT": 45,
      "DELETE": 46,
      "": 47,
      "0": 48,
      "1": 49,
      "2": 50,
      "3": 51,
      "4": 52,
      "5": 53,
      "6": 54,
      "7": 55,
      "8": 56,
      "9": 57,
      "COLON": 58,
      "SEMICOLON": 59,
      "LESS_THAN": 60,
      "EQUALS": 61,
      "GREATER_THAN": 62,
      "QUESTION_MARK": 63,
      "AT": 64,
      "A": 65,
      "B": 66,
      "C": 67,
      "D": 68,
      "E": 69,
      "F": 70,
      "G": 71,
      "H": 72,
      "I": 73,
      "J": 74,
      "K": 75,
      "L": 76,
      "M": 77,
      "N": 78,
      "O": 79,
      "P": 80,
      "Q": 81,
      "R": 82,
      "S": 83,
      "T": 84,
      "U": 85,
      "V": 86,
      "W": 87,
      "X": 88,
      "Y": 89,
      "Z": 90,
      "OS_KEY": 91,
      "": 92,
      "CONTEXT_MENU": 93,
      "": 94,
      "SLEEP": 95,
      "NUMPAD0": 96,
      "NUMPAD1": 97,
      "NUMPAD2": 98,
      "NUMPAD3": 99,
      "NUMPAD4": 100,
      "NUMPAD5": 101,
      "NUMPAD6": 102,
      "NUMPAD7": 103,
      "NUMPAD8": 104,
      "NUMPAD9": 105,
      "MULTIPLY": 106,
      "ADD": 107,
      "SEPARATOR": 108,
      "SUBTRACT": 109,
      "DECIMAL": 110,
      "DIVIDE": 111,
      "F1": 112,
      "F2": 113,
      "F3": 114,
      "F4": 115,
      "F5": 116,
      "F6": 117,
      "F7": 118,
      "F8": 119,
      "F9": 120,
      "F10": 121,
      "F11": 122,
      "F12": 123,
      "F13": 124,
      "F14": 125,
      "F15": 126,
      "F16": 127,
      "F17": 128,
      "F18": 129,
      "F19": 130,
      "F20": 131,
      "F21": 132,
      "F22": 133,
      "F23": 134,
      "F24": 135,
      "": 136,
      "": 137,
      "": 138,
      "": 139,
      "": 140,
      "": 141,
      "": 142,
      "": 143,
      "NUM_LOCK": 144,
      "SCROLL_LOCK": 145,
      "WIN_OEM_FJ_JISHO": 146,
      "WIN_OEM_FJ_MASSHOU": 147,
      "WIN_OEM_FJ_TOUROKU": 148,
      "WIN_OEM_FJ_LOYA": 149,
      "WIN_OEM_FJ_ROYA": 150,
      "": 151,
      "": 152,
      "": 153,
      "": 154,
      "": 155,
      "": 156,
      "": 157,
      "": 158,
      "": 159,
      "CIRCUMFLEX": 160,
      "EXCLAMATION": 161,
      "DOUBLE_QUOTE": 162,
      "HASH": 163,
      "DOLLAR": 164,
      "PERCENT": 165,
      "AMPERSAND": 166,
      "UNDERSCORE": 167,
      "OPEN_PAREN": 168,
      "CLOSE_PAREN": 169,
      "ASTERISK": 170,
      "PLUS": 171,
      "PIPE": 172,
      "HYPHEN_MINUS": 173,
      "OPEN_CURLY_BRACKET": 174,
      "CLOSE_CURLY_BRACKET": 175,
      "TILDE": 176,
      "": 177,
      "": 178,
      "": 179,
      "": 180,
      "VOLUME_MUTE": 181,
      "VOLUME_DOWN": 182,
      "VOLUME_UP": 183,
      "": 184,
      "": 185,
      "SEMICOLON": 186,
      "EQUALS": 187,
      "COMMA": 188,
      "MINUS": 189,
      "PERIOD": 190,
      "SLASH": 191,
      "BACK_QUOTE": 192,
      "": 193,
      "": 194,
      "": 195,
      "": 196,
      "": 197,
      "": 198,
      "": 199,
      "": 200,
      "": 201,
      "": 202,
      "": 203,
      "": 204,
      "": 205,
      "": 206,
      "": 207,
      "": 208,
      "": 209,
      "": 210,
      "": 211,
      "": 212,
      "": 213,
      "": 214,
      "": 215,
      "": 216,
      "": 217,
      "": 218,
      "OPEN_BRACKET": 219,
      "BACK_SLASH": 220,
      "CLOSE_BRACKET": 221,
      "QUOTE": 222,
      "": 223,
      "META": 224,
      "ALTGR": 225,
      "": 226,
      "WIN_ICO_HELP": 227,
      "WIN_ICO_00": 228,
      "": 229,
      "WIN_ICO_CLEAR": 230,
      "": 231,
      "": 232,
      "WIN_OEM_RESET": 233,
      "WIN_OEM_JUMP": 234,
      "WIN_OEM_PA1": 235,
      "WIN_OEM_PA2": 236,
      "WIN_OEM_PA3": 237,
      "WIN_OEM_WSCTRL": 238,
      "WIN_OEM_CUSEL": 239,
      "WIN_OEM_ATTN": 240,
      "WIN_OEM_FINISH": 241,
      "WIN_OEM_COPY": 242,
      "WIN_OEM_AUTO": 243,
      "WIN_OEM_ENLW": 244,
      "WIN_OEM_BACKTAB": 245,
      "ATTN": 246,
      "CRSEL": 247,
      "EXSEL": 248,
      "EREOF": 249,
      "PLAY": 250,
      "ZOOM": 251,
      "": 252,
      "PA1": 253,
      "WIN_OEM_CLEAR": 254,
      "": 255
    };
    
    //functions
    var keys = {}
    function handleKeyPress(evt) {
      let { keyCode, type } = evt || Event; // to deal with IE
      let isKeyDown = (type == 'keydown');
      keys[keyCode] = isKeyDown;
    
      if(isKeyDown && type == "D" && shortcut_delete_queue.map(i => keys[i]).every(Boolean)){
         localStorage.setItem("nndownload-queue", Array());
      }  

      if(isKeyDown && shortcut_download_queue.map(i => keys[i]).every(Boolean)){
        console.log(Object.values(vis["data"]).join('\n'));
        var blob = new Blob([Object.values(vis["data"]).join('\n')], {type: "text/plain;charset=utf-8"});
        saveAs(blob, name_file_to_download);
        Object.values(keys).map(x => false)
        if(clear_queue){localStorage.setItem("nndownload-queue", Array());}
      }
      
      if(isKeyDown && shortcut_in_use.map(i => keys[i]).every(Boolean) && regex.test(window.location.href)){
        vis["data"][Object.keys(vis["data"]).length] = window.location.href;
        localStorage.setItem("nndownload-queue", JSON.stringify(vis));
        console.log(vis["data"]);
        console.log(JSON.stringify(vis));
        if(close_tab){window.close();}
      }
    };
    
    //main
    shortcut_in_use = shortcut_in_use.map(function(e) {
      return Number.isInteger(e) ? e : alias[e.toUpperCase()];
    });
    
    shortcut_delete_queue = shortcut_delete_queue.map(function(e) {
      return Number.isInteger(e) ? e : alias[e.toUpperCase()];
    });

    shortcut_download_queue = shortcut_download_queue.map(function(e) {
      return Number.isInteger(e) ? e : alias[e.toUpperCase()];
    });
    
    var sto = localStorage.getItem("nndownload-queue") ? localStorage.getItem("nndownload-queue") : '{"data":{}}';
    var vis = JSON.parse(sto);
    vis["data"] = !vis["data"] ? Array() : vis["data"];
    
    
    window.addEventListener("keyup", handleKeyPress);
    window.addEventListener("keydown", handleKeyPress);
    ```

## Option A:
1. Click the EAB extension toolbar button. This will open the "Application setup" tab.
2. In order, what you need to insert:
    * Display Name: The name of the application in EAB. Irrelevant.
    * Executable Name: your CMD path. (In most cases C:\Windows\System32\cmd.exe without quotes)
    * Arguments: /s/c start PATH-TO-YOUR-BATH-FILE [HREF] (substitute PATH-TO-YOUR-BATH-FILE with the correct path)
    * Placement: check "Toolbar button"
    * Close Tab: check "Close the source tab when the command is executed"
    * Click on the button "Update Application" on the right
3. Click on the EAB extension toolbar button to download the media in the current tab and close it

### Downsides(A):
* Each download will open a new cmd window.
* Each new window will require a login.
* Each CMD window is a child process of the browser. (in general, if you close the browser the CMDs will be terminated)


## Option B1:
Same as option A. What change is the bat file.

Links will be saved in a local file. Use nndownload to download them manually.

### Downsides(B1):
* The download needs to be started manually from CMD

## Option B2:
1. Go to a page which media you want to download
2. Use the shortcut defined in shortcut_in_use
3. Repeat 1-2 until you want to download
4. Use the shortcut defined in shortcut_download_queue to start the download of a file with name defined in name_file_to_download that contains all your saved links.
5. If your parameter clear_queue is set to true the saved links queue will be automatically cleared otherwise you need to use the shortcut defined in shortcut_delete_queue

### Downsides(B2):
* The download needs to be started manually from CMD
* Need to download the file manually with the browser
* The old links removal might be a bit tricky compared to B1


## Option C:
1. Click the EAB extension toolbar button. This will open the "Application setup" tab.
2. In order what you need to insert:
    * Display Name: the name of application in EAB. Irrelevant.
    * Executable Name: your CMD path. (In most cases C:\Windows\System32\cmd.exe)
    * Arguments: /s/c start PATH-TO-YOUR-BATH-FILE [PRE_SCRIPT] (substitute PATH-TO-YOUR-BATH-FILE with the correct path or
/s/c start PATH-TO-YOUR-BATH-FILE with the path to nndownload.exe)
    * Pre JavaScript: 
        ```javascript
        function testing_fun() {
        var sto = localStorage.getItem("nndownload-queue") ? localStorage.getItem("nndownload-queue") : '{"data":{}}';
        var vis = JSON.parse(sto);
        vis["data"] = !vis["data"] ? Array() : vis["data"];
        localStorage.setItem("nndownload-queue", Array());
        return(Object.values(vis["data"]))
        }
        
        testing_fun();
        ```
    * Placement: check "Toolbar button"
    * Close Tab: uncheck "Close the source tab when the command is executed"
    * Click on the button "Update Application" on the right
3. Parameters inside the userscript should be changed as:
   * shortcut_in_use: [67, 'A', 't'] (Decide a shortcut, now it's c,a,t pressed at the same time. Look at Alias dictionary for key names/number. No limit to keys)
   * close_tab: true (if false tab will stay open)
   * type: "C"; (or anything else that is not "C")
4. Save the userscript
5. Go to a page which media you want to download
6. Use the shortcut defined in shortcut_in_use
7. Repeat 5-6 until you want to download
8. Click on the EAB extension toolbar button to download the saved links
9. The saved links queue will be automatically cleared

### Downsides(C):
* When the CMD window is opened, the saved list of links will be deleted
* Each CMD window is a child process of the browser. (in general, if you close the browser the CMDs will be terminated)

## Option D:
1. Click the EAB extension toolbar button. This will open the "Application setup" tab.
2. In order what you need to insert:
    * Display Name: the name of application in EAB. Irrelevant.
    * Executable Name: your CMD path. (In most cases C:\Windows\System32\cmd.exe)
    * Arguments: /s/c start PATH-TO-YOUR-BATH-FILE [PRE_SCRIPT] (substitute PATH-TO-YOUR-BATH-FILE with the correct path or
/s/c start PATH-TO-YOUR-BATH-FILE with the path to nndownload.exe)
    * Pre JavaScript: 
        ```javascript
        function testing_fun() {
        var sto = localStorage.getItem("nndownload-queue") ? localStorage.getItem("nndownload-queue") : '{"data":{}}';
        var vis = JSON.parse(sto);
        vis["data"] = !vis["data"] ? Array() : vis["data"];
        return(Object.values(vis["data"]))
        }
        
        testing_fun();
        ```
    * Placement: check "Toolbar button"
    * Close Tab: uncheck "Close the source tab when the command is executed"
    * Click on the button "Update Application" on the right
3. Parameters inside the userscript should be changed as:
   * shortcut_in_use: [67, 'A', 't'] (Decide a shortcut, now it's c,a,t pressed at the same time. Look at Alias dictionary for key names/number. No limit to keys)
   * close_tab: true (if false tab will stay open)
   * type: "D";
   * shortcut_delete_queue: ['a', 65, 'C'] (Decide a shortcut, now it's a,b,c pressed at the same time. Look at Alias dictionary for key names/number. No limit to keys)
4. Save the userscript
5. Go to a page which media you want to download
6. Use the shortcut defined in shortcut_in_use
7. Repeat 5-6 until you want to download
8. Click on the EAB extension toolbar button to download the saved links
9. If the downloads are successful you can clear the saved links queue by using the shortcut defined in shortcut_delete_queue. Otherwise, repeat 8

### Downsides(D):
* To delete the saved lists of links, an additional shortcut press is necessary.
* Each CMD window is a child process of the browser. (in general, if you close the browser the CMDs will be terminated)