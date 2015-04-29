#Log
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