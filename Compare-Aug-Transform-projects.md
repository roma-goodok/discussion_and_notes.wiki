
#### Before links:
- https://github.com/roma-goodok/discussion_and_notes/wiki/3D-ML-Dev-components
- https://github.com/roma-goodok/discussion_and_notes/wiki/Composed-augmentation-(multimodal-2D,-3D)
- https://github.com/roma-goodok/torchrelay_dev/wiki/Sources-of-ideas


### Sorces

- kaolin
https://github.com/NVIDIAGameWorks/kaolin

- pytorch3d
https://github.com/facebookresearch/pytorch3d/ mesh structures (diff rendering, packed batches (to model on GPU)

- albumentation (2D)
https://github.com/albumentations-team/albumentations
https://github.com/albumentations-team/albumentations_examples

- torchio (volumetric)
https://github.com/fepegar/torchio

- mmdetection3d
https://github.com/open-mmlab/mmdetection3d

- OpenPCDet  
https://github.com/open-mmlab/OpenPCDet

- Det3D
https://github.com/poodarchu/Det3D

- MONAI
https://github.com/Project-MONAI/MONAI

- torchvision

- imgaug

- torchvision

- torch-points3d
https://github.com/nicolas-chaulet/torch-points3d

### Features

- Data (PC/ Mesh)
- Transforms
- Conversion (Mesh to PC, Volume and so on)
- IO (read files, load datasets, to tensor cpu/gpu, bathes)
- Architectural Features ( Interface, Random Transform, Base Item)

### Around
 - Example of task of transformations 
 - Example of dataset
 - Example of model

#### Conclusions

1. Choise base project (e.g. MONAI)
2. Use adaptors for transforms (2D and 3D)
3. Use third-party IO conversion routines
