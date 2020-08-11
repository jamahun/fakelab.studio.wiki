## CycleGAN
The following is documentation from https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix

### Clone Repo
```
git clone https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
cd pytorch-CycleGAN-and-pix2pix
```

### Install Dependencies
`pip install -r requirements.txt`

### Upload Data Images
1. Make the following directory `~/pytorch-CycleGAN-and-pix2pix/datasets/fakelabCG` 
2. Inside this directory create 2 folders called `trainA` and `trainB`. Upload your training images in to the relevant folders.
3. Upload the relevant datasets to both folders, cycleGAN will train your model in both directions from trainAtotrainB and from trainBtotrainA

### Execute training
Create a shell script train_cyclegan.sh to execute training
```
DATASET_NAME=fakelabCG
MODEL_NAME=fakelabCG

python train.py --dataroot ./datasets/$DATASET_NAME --name $MODEL_NAME --model cycle_gan --no_dropout --display_freq 10
```
Make the file executable by right click > properties > permissions or `chmod +x train_cyclegan.sh`

Start training with `bash train_cyclegan.sh`

Start the display with `bash display.sh`