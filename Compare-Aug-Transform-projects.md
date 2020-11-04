
#### Before links:
- https://github.com/roma-goodok/discussion_and_notes/wiki/3D-ML-Dev-components
- https://github.com/roma-goodok/discussion_and_notes/wiki/Composed-augmentation-(multimodal-2D,-3D)
- https://github.com/roma-goodok/torchrelay_dev/wiki/Sources-of-ideas


### Sorces

| Project | Datatypes | Urls | Features | 
| -------------------|--------|  ---- | --- |
| [kaolin](https://github.com/NVIDIAGameWorks/kaolin) |  | | |
| [pytorch3d](https://github.com/facebookresearch/pytorch3d/) |  mesh, points cloud | | diff rendering, packed batches <br /> (to model on GPU); [packed batches](https://github.com/facebookresearch/pytorch3d/blob/master/docs/notes/batching.md); [class Meshes](https://github.com/facebookresearch/pytorch3d/blob/abd390319c83077686d1f1f5cd5ea126088724ec/pytorch3d/structures/meshes.py#L10)  |
| [albumentation (2D)](https://github.com/albumentations-team/albumentations) | 2D images | [examples](https://github.com/albumentations-team/albumentations_examples); [multi-tasking](https://medium.com/pytorch/multi-target-in-albumentations-16a777e9006e); ["multi-modal compose"](https://github.com/albumentations-team/albumentations/blob/master/albumentations/core/composition.py#L120)| |
| [torchio](https://github.com/fepegar/torchio) | volumetric | |
| [mmdetection3d](https://github.com/open-mmlab/mmdetection3d) | points cloud + 2D images | |
| [OpenPCDet](https://github.com/open-mmlab/OpenPCDet) | | |
| [Det3D](https://github.com/poodarchu/Det3D) | | |
| [MONAI](https://github.com/Project-MONAI/MONAI) | volumetric, 2D images | [tutorials](https://github.com/Project-MONAI/tutorials) | |
| [torchvision](https://github.com/pytorch/vision) | | |
| [imgaug](https://github.com/aleju/imgaug) | 2D images | |
| [torch-points3d](https://github.com/nicolas-chaulet/torch-points3d) | points cloud | |
| [pytorch_geometric](https://github.com/rusty1s/pytorch_geometric) | meshes, graphs | |
| [detectron2](https://github.com/facebookresearch/detectron2) | 2D images? | |


[transforms_classification](https://github.com/goodok/transforms_templates/tree/main/transforms_templates/docs/transforms_classification)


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
