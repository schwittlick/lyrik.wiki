Both version 4 and 5 of cuDNN are stored here

    /mnt/drive1/setup/cudnn4
    /mnt/drive1/setup/cudnn5

For now we don't have a nice process of switching inbetween versions, **currently version 4 is installed**. 

In order to **change to version 4**:

    cp /mnt/drive1/setup/cudnn4/lib64/cudnn.so /usr/local/cuda/lib64/
    cp /mnt/drive1/setup/cudnn4/include/cudnn.h /usr/local/cuda/include/

or **change to version 5**:

    cp /mnt/drive1/setup/cudnn5/lib64/cudnn.so /usr/local/cuda/lib64/
    cp /mnt/drive1/setup/cudnn5/include/cudnn.h /usr/local/cuda/include/