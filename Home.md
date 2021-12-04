How to use nndownload with the press of a button (almost)

this guide is my solution in finding a way to download and close tabs automatically from niconico

NOTE 1: This both my first Javascript and Bash script. I normally program in R and sometimes Python.
NOTE 2: All of this was created in half a day.
NOTE 3: English is not my native language.
NOTE 4: I've tested this solution only for the combination Windows 10/Firefox 94

I found three types of solutions:
A. If you want to download a single video each time you press a button.
B. If you want to download by batch and delete saved links automatically when nndownload start.
C. If you want to download by batch and delete saved links at user input.

General prerequisites:
1. Tested that downloading something using nndownload via cmd works.
2. install [External Application Button](https://add0n.com/external-application-button.html)
3. install the [native client](https://github.com/andy-portmen/native-client/releases).

    3a. [How to install the native client](https://add0n.com/external-application-button.html#faq7)

    3b. [Why does it need admin privilege? Can we not give it?](https://add0n.com/external-application-button.html#faq6)

Solution A:
1. Create a BAT file as

```bat
@echo off

```

2. Click the extension button on the toolbar. This will open the "Application setup" tab.

3. 





