# My collection of BAT Files to automate my workflow

## txt-emacs-open.bat

``` batchfile
c:\windows\system32\wsl.exe -e /usr/bin/bash -c "emacs $(wslpath '%1')"
```

This bat file will open files from windows and open them in WSL which will then run them in Emacs.

Go to default options, and set this file as default for file types 
