You may need to downgrade the gcc version using following commands
```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-5 g++-5
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5
```
## Install dependencies
```
luarocks install nngraph
luarocks install class
luarocks install display
```

## CycleGAN
The following is documentation from https://github.com/junyanz/CycleGAN

### Clone Repo
```
git clone https://github.com/junyanz/CycleGAN
cd CycleGAN
```

### Upload Data Images
1. Make the following directory `CycleGAN/datasets/fakelabCG` 
2. Inside this directory create 2 folders called `trainA` and `trainB`. Upload your training images in to the relevant folders.
3. Upload the relevant datasets to both folders, cycleGAN will train your model in both directions from trainAtotrainB and from trainBtotrainA

### Train a Model
```
DATA_ROOT=./datasets/fakelabCG name=fakelabCG th train.lua
```

### Display Training Epochs
In the terminal execute the following:
```
th -ldisplay.start 8000 0.0.0.0
```
Then open a web browser in the paperspace virtual desktop and open this URL `http://localhost:8000`

....
https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix - fix this tomorrow.
