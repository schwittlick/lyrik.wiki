For command line GPU load info:

    nvidia-smi

Check filesize of a folder:

    du -hs **foldername**

Find out who is running a task, e.g. of a GPU memory intensive task you see via nvidia-smi:

    ps u **PID**

Count files in folder

    ls -F **foldername **| grep -v / | wc -l

Get random file from folder

    find **foldername **-type f | shuf -n 1

Measure the execution time of a terminal process

    time **command**

Repeatedly watch GPU

    watch -n 0,1 ndivia-smi