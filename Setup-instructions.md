### requirements
* an NVIDIA GPU with CUDA 7.5 and cuCNN v4
* dependencies for caffe as listed at
  * [caffe's website](http://caffe.berkeleyvision.org/installation.html) 
  * or in [the official caffe dockerfile](https://github.com/BVLC/caffe/blob/master/docker/standalone/gpu/Dockerfile).

### installation
##### clone the repo and its submodules
```
git clone https://github.com/TuragaLab/caffe-janelia.git
cd caffe-janelia/
git submodule init
git submodule update  # clones the submodules 'caffe' and 'PyGreentea'
```
Note that caffe will be in the folder `caffe_gt`
##### Install caffe
```
cd caffe-janelia/caffe_gt
cp Makefile.config.turagalab Makefile.config  # you might have to edit this depending on your python installation
make pycaffe -j`nproc`
```
##### install python dependencies

* for pycaffe, listed at `caffe-janelia/caffe_gt/python/requirements.txt`
  * if you use pip, you can do

  `cat caffe-janelia/caffe_gt/python/requirements.txt | xargs -n1 sudo pip install`

* for PyGreentea
  * `seaborn`
  * `pycrypto`, which is included in Anaconda I think