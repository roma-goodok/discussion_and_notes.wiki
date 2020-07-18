
## Engines

- SparseConvNet -  https://github.com/facebookresearch/SparseConvNet 
- MinkowskyEngine - https://github.com/NVIDIA/MinkowskiEngine
- SpConv - https://github.com/traveller59/spconv

## Choosing

### Model

Requirements

- NN type: U-Net, to test UpScale and deconvolutions.
- task: and/or
   - segmentation (classify points)
   - detection (detect boxes and classes)
- possibility of implementation the models with the same layers, number of parametres for every engines.

Candidates or baselines

- [votenet](https://github.com/facebookresearch/votenet)
   - task: detection

### Dataset

Requirements

- Simple and well described for downloading, deployment, 

Candidates
- scannet (download https://github.com/nicolas-chaulet/torch-points3d/tree/master/scripts/datasets   )
- sunrgbd


### Transformations, augmentation

Requirements

- the same for every experiments (except for technical transformation for the Inputlayer respectively to engines)
- configuration and description e.g. [mmdetection-albumentation](https://github.com/open-mmlab/mmdetection/blob/master/configs/albu_example/mask_rcnn_r50_fpn_albu_1x_coco.py)


### ML train engine and routines

Candidates

- [pytorch-lightning](https://github.com/PyTorchLightning/pytorch-lightning)  (training)
- [mmdetection3d](https://github.com/open-mmlab/mmdetection3d) (training, config)
- [hydra](https://hydra.cc/) (config)
- loggers ([Neptune](https://neptune.ai/))
- https://github.com/nicolas-chaulet/torch-points3d/blob/master/torch_points3d/models/segmentation/minkowski.py