* Draft! Work in progress....scraps of ideas and observations


## Libraries

### 2D
https://github.com/aleju/imgaug  

https://github.com/albu/albumentations (slides 2019 Oct, see slide #30 [iglovikov's prezo , slide 30 about future plans](https://slides.com/vladimiriglovikov/deck-18/#/0/30) GPU, PointsCloud

### 3D volumetric

* https://github.com/Project-MONAI/MONAI  
MONAI Colab 3D segmentation example by Catalyst:  [2007.monai-catalyst.segmentation_3d.ipynb](https://colab.research.google.com/drive/15wJus5WZPYxTYE51yBhIBNhk9Tj4k3BT?usp=sharing)  

* very draft https://github.com/ashawkey/volumentations 


### 3D sparse (PointsCloud, meshes)
https://github.com/goodok/fastai_sparse

very draft, inspired by albumentation: https://github.com/kumuji/volumentations  

# triangle Mesh, Graph

[pytorch_geometry (torch_geometric/data/data.py)](https://github.com/rusty1s/pytorch_geometric/blob/master/torch_geometric/data/data.py)

# Use cases

# Multi-target: 
Apply the same transforms to several targets (images or masks) example:

Can be controlled by dict('target key', 'type'):
https://github.com/albumentations-team/albumentations_examples/blob/master/notebooks/example_multi_target.ipynb
https://github.com/albumentations-team/albumentations/issues/422


# Multi modal (synchronised or not) transforms


MONAI plans ([link](https://github.com/Project-MONAI/MONAI/wiki/Developer-Guide-Transforms))
```

(WIP) generic adaptors that harmonize various interfaces across:

vanilla transform
dictionary-based transform
data transform in other packages (such as torchvision)
```

# Synchronized custom transform (e.g. 2D + 3D horizontal flipping)
for example - img0 = left view image, img1 = front view image, img2 = right view image
Apply horizontal flip transform:  img0 = img2; img2 = img1; 

Low priority: sync with camera's parameters (position, FOV and so on)

# Sync transform with reindexed keypoints/labels
(for example keypoint[0] - is left eye center, keypoint[1] is right eye center and after applying Horizontal Flip keypoints should be remaped)
or camera position

https://opendatascience.slack.com/archives/CGHGA0DQC/p1593189349267300
https://github.com/albumentations-team/albumentations/pull/505


## Data item: dictionary (MONAI, pytorch version of frustrum-net etc) or class l object(fastai.DataItem, pytorch geometry data) or ?
collate function for multi model data (image(s) + mesh(es) + DCOM(s) + metha data)

second: data item == dict ("input_dict"), augmentation transform: monster function (https://github.com/traveller59/second.pytorch/blob/1dcf6152ac3acf230a51af63af933b3e544c42e2/second/data/preprocess.py)

# Example of integration (Albumentation +mmdetection)
https://github.com/open-mmlab/mmdetection/commit/d88ad8fc32a6cce46c72619a16b85226360a7ba2

# Example of integration (catalyst + Kornia GPU augmentation)
https://github.com/catalyst-team/catalyst/pull/862/commits/7d170399d3ec7c0c51d952815d65492cbc69be11

# Example of integration MONAI + transforms from other libs:
https://github.com/Project-MONAI/MONAI/blob/master/examples/notebooks/integrate_3rd_party_transforms.ipynb
https://github.com/Project-MONAI/MONAI/blob/master/monai/transforms/adaptors.py
```
transform = Compose(monai_transforms + [
    itk_transforms,
    # add another dim as BatchGenerator and Rising expects shape [B, C, H, W, D]
    AddChanneld(keys=['image', 'label']),
    adaptor(batch_generator_transforms, {'image': 'image'}),
    ToTensord(keys=['image', 'label']),
    adaptor(rising_transforms, {'image': 'image', 'label': 'label'}),
    # squeeze shape from [B, C, H, W, D] to [C, H, W, D] for TorchIO transforms
    SqueezeDimd(keys=['image', 'label'], dim=0),
    adaptor(torchio_transforms, 'image', {'image': 'data'})
])
```
```