### requirements
* an NVIDIA GPU with CUDA 7.5 and cuDNN v4
* alternatively, an AMD GPU or Intel CPU with OpenCL support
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
cp Makefile.config.turagalab Makefile.config 
make pycaffe -j`nproc`
```
You might have to edit `Makefile.config` depending on your python installation or other dependencies.
##### install python dependencies

* for pycaffe, listed at `caffe-janelia/caffe_gt/python/requirements.txt`
  * if you use pip, you can do

  `cat caffe-janelia/caffe_gt/python/requirements.txt | xargs -n1 sudo pip install`

* for PyGreentea
  * `pypng`
  * `seaborn`
  * `pycrypto`, which is included in Anaconda I think

### Testing with an example
A sample model training setup is located at `caffe-janelia/examples/fibsem_segmentation/`. 
To start training the model, do:
```
cd caffe-janelia/examples/fibsem_segmentation/
python mknet.py
python train.py
```
