#Log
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