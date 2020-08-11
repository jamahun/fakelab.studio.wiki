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
1. Create a shell script `train_cyclegan.sh` to execute training
```
dataset_name=fakelabCG
model_name=fakelabCG

python train.py --dataroot ./datasets/$dataset_name --name $model_name --model cycle_gan --no_dropout --display_freq 10
```

Make the file executable by right click > properties > permissions or `chmod +x train_cyclegan.sh`  

Start training with `bash train_cyclegan.sh`  
Start the display with `bash display.sh`