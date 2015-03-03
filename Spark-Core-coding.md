# Setup

    # npm install -g spark-cli

Add the following to emacs (eg. in ~/.emacs.d/lisp/init-local.el if using Purcell's config)

    (setq auto-mode-alist
      (append '(("\\.h$" . c++-mode) ("\\.cpp$" . c++-mode) ("\\.ino$" . c++-mode)) auto-mode-alist))

Run command to login to spark:

    $ spark login

# Get spark core id

    $ spark list

# Compile and push
## Using make (preferred)

    $ make
    $ make install SPARK_CORE_ID={id of the core}

## Using spark command (backup plan)

    $ spark compile main.ino firmware.bin
    $ spark flash {id of the core} firmware.bin

# Monitor variables through spark (way easier than web)

    $ spark monitor {id of the core} {variable name} 500

Number at the end is delay in ms, min value I recall is 200, something like 500 or 1000 seems sensible

# Happy hacking :)