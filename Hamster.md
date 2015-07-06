# Specifications
* 2 x [Xeon E5-2620v3 processors](http://ark.intel.com/products/83352/Intel-Xeon-Processor-E5-2620-v3-15M-Cache-2_40-GHz) (more detailed spec sheet [here](http://www.cpu-world.com/CPUs/Xeon/Intel-Xeon%20E5-2620%20v3.html))
* 4 x [GTX 980 GPUs](http://devblogs.nvidia.com/parallelforall/maxwell-most-advanced-cuda-gpu-ever-made/)

#Log
* 7/07/15: Installed [upfirdn](https://code.google.com/p/upfirdn/) for python 2.7.9
* 6/18/15: NFS mount for pulsar scans /mnt/disks/1/0/completed /mnt/completed
* 6/15/15: notebook version of ipython installed: pip install ipython[notebook]
* 4/29/15: NFS
  * NFS server on Mark6-4016: root@Mark6-4016:~# apt-get install nfs-kernel-server nfs-common
  * NFS client tools on hamster: yum install nfs-utils nfs-utils-lib
  * update /etc/exports on mark6-4016, restart nfsd
  * mount on hamster: mount mark6-4016:/home/oper /mnt/oper
* 4/23/15: FFTW
  * installed FFTW [yum install fftw.x86_64 fftw-devel.x86_64]
  * set python 2.7.9 as default for root [pyenv local 2.7.9]
  * installed pyFFTW (pip for 2.7.9) [pip install pyFFTW, pip install pyFFTW3]
* 4/16/15: Removed factory installed cuda toolkit (v6.5) and upgraded to v7.0 using `yum`.
  * Updated `PATH` and `LD_LIBRARY_PATH` set `in /etc/profile.d/cuda.*` to include `/usr/local/cuda-7.0`. The RPM was broken (nvidia_uvm module was not installed), after install the [bugfix](https://devtalk.nvidia.com/default/topic/820564/cuda-7-rpm-for-centos7-rhel7-appears-to-be-broken-nvidia-uvm-kmod-fails/) is:
```
$ cd /var/lib/dkms/nvidia/346.46
$ sudo ln -s source build
$ sudo yum reinstall nvidia-uvm-kmod
```
* 4/16/15: Compiled CUDA Toolkit examples in `/home/shared/NVIDIA_CUDA-7.0_Samples`.
* 4/23/15: Added [pycuda](http://documen.tician.de/pycuda/index.html) and [scikits.cuda](http://scikit-cuda.readthedocs.org/en/latest/) to pyenv 2.7.9
* 4/23/15: To invoke correct ipython for pyenv, consider aliasing `ipython` to `python /usr/bin/ipython`.