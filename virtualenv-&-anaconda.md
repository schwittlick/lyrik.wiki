# virtualenv
The global virtualenvs are stored in **/mnt/drive1/virtualenvs/**. In order to activate one of them use:

    workon *virtualenvname*

Currently the virtualenv that has all dependencies installed is called **caffe**:

    workon caffe

# anaconda
The global anaconda environments are stored in **/mnt/drive1/tools/anaconda2/envs/**. In order to activate one of them use:

    source activate *envname*

    e.g. source activate caffe

Quick info: http://conda.pydata.org/docs/_downloads/conda-cheatsheet.pdf


## Anaconda Environment 'py3'
created a symlink to find boost for python3:

    ln -s /usr/lib/x86_64-linux-gnu/libboost_python-py35.so /usr/lib/x86_64-linux-gnu/libboost_python3.so