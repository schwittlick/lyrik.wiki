[Jupyter](http://jupyter.org/) is installed into the 'caffe' virtualenv. This lets us launch IPython notebooks which are remotely connected to the server. [tutorial](http://www.datasciencebytes.com/bytes/2015/12/18/using-jupyter-notebooks-securely-on-remote-linux-machines/)

1) Server-side:

    workon caffe
    jupyter notebook --no-browser

This launches the jupyter server on lyrik. 

2) Client-side

    ssh -i /path/to/ssh/key -NL 8157:localhost:8888 user@server

There is no confirmation or anything. It's just working...
Then you can open `localhost:8157` in your local browser and work with notebooks, remotely connected to the server.