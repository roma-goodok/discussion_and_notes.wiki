# Problem statement
For new project we have to implement tools for data processing and training process management from scratch
Solution: consider to re-use existing tools or bring 3d-party

## ML Project pipe-line
![](https://miro.medium.com/max/700/1*3FQbrDoP1w1oibNPj9YeDw.png)
image source: [link](https://towardsdatascience.com/the-data-science-workflow-43859db0415)

## 3D ML dev framework Scope: 

| in scope of ML dev    	| out of scope (responsibility of product team of devops)                                                                                                  	|
|-----------------------	|----------------------------------------------------------------------------------------------------------------	|
| Modeling              	| Data gathering/preprocessing <br>input point for ML - preprocessed datasets with defined format and contains 	|
| Experiments tracking  	| Deployment (devops / product team responsibility)<br>end point for ML are weights, code, config or docker container             	|
| Exploratory analysis  	| Monitoring in prod (product team)                                                                              	|


<table class="tg" style="undefined;table-layout: fixed; width: 1109px">
<colgroup>
<col style="width: 218px">
<col style="width: 210px">
<col style="width: 120px">
<col style="width: 121px">
<col style="width: 148px">
<col style="width: 104px">
<col style="width: 112px">
<col style="width: 76px">
</colgroup>
<thead>
  <tr>
    <th class="tg-0pky">component</th>
    <th class="tg-0pky">scope/responsibility</th>
    <th class="tg-0pky">is product specific?</th>
    <th class="tg-0pky">is 3D specific?</th>
    <th class="tg-0pky">example</th>
    <th class="tg-0pky">2D ML example</th>
    <th class="tg-0pky">3D ML example</th>
    <th class="tg-0pky">comments</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">Config/parameters</td>
    <td class="tg-0pky"></td>
    <td class="tg-llyw">-</td>
    <td class="tg-llyw">-</td>
    <td class="tg-0pky"><a href="https://medium.com/pytorch/hydra-a-fresh-look-at-configuration-for-machine-learning-projects-50583186b710" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">Hydra</span></a><br><a href="https://github.com/open-mmlab/mmcv/blob/master/mmcv/utils/config.py" target="_blank" rel="noopener noreferrer">mmcv, mm detection configs</a></td>
    <td class="tg-0pky"><a href="https://github.com/open-mmlab/mmdetection" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">mmdetection</span></a><br></td>
    <td class="tg-0pky"><a href="https://github.com/open-mmlab/mmdetection3d" target="_blank" rel="noopener noreferrer"><span style="text-decoration:underline">mmdetection3d</span></a><br><a href="https://github.com/poodarchu/Det3D" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">Det3D</span></a><br><a href="https://github.com/open-mmlab/OpenPCDet" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">OpenPCDet</span></a></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Experiment tracking</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">og artifacts and metrics</span><br><span style="font-weight:400;font-style:normal">dashboard</span><br><span style="font-weight:400;font-style:normal">experiment review with team</span><br><span style="font-weight:400;font-style:normal">as options: hyper-parameter optimizer.</span><br><span style="font-weight:400;font-style:normal">See</span><br><a href="https://medium.com/neptune-ai/https-medium-com-neptune-ml-how-experiment-management-can-improve-the-roi-of-your-machine-learning-projects-ed805618817c" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">motivation</span></a></td>
    <td class="tg-llyw"></td>
    <td class="tg-llyw"></td>
    <td class="tg-0pky"><a href="https://wiki.aligntech.com/download/attachments/138053184/image2019-4-9_18-2-6.png?version=1&modificationDate=1554796910272&api=v2" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">pytorch lightning.loggers</span></a><br><a href="https://docs.neptune.ai/" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">neptune.ai</span></a><br><a href="https://www.wandb.com/" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">wandb﻿</span></a><br><a href="https://mlflow.org/" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">mlfow.org</span></a><br><a href="https://deepkit.ai/" target="_blank" rel="noopener noreferrer">https://deepkit.ai/ </a><br><a href="https://github.com/allegroai/trains" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">allegroai/trains</span></a><br></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Train/predict engine</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">all engineere  harness to train deep learning models</span><br><span style="font-weight:400;font-style:normal">(multi gpu, optimizers, samplers,  tricks and so on)</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-z80m">no<br>* but there are some specific loss functions, postprocessing (3D boxes) and metrics<br>* <span style="font-weight:400;font-style:normal">packed batch (pytorch3d, SparseConvNet)</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">keras</span><br><span style="font-weight:400;font-style:normal">pytorch lightning</span><br><span style="font-weight:400;font-style:normal">ignite</span><br><span style="font-weight:400;font-style:normal">catalyst</span><br><span style="font-weight:400;font-style:normal">kekas</span></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">I/O, functional transforms</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">load from files</span><br><span style="font-weight:400;font-style:normal">transformations</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">No - for general usage</span><br><span style="font-weight:400;font-style:normal">IO - yes</span><br><span style="font-weight:400;font-style:normal">transforms - maybe</span></td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">image:</span><br><span style="font-weight:400;font-style:normal">OpenCV</span><br><span style="font-weight:400;font-style:normal">PIL/Pillow</span></td>
    <td class="tg-0pky"><a href="https://github.com/mikedh/trimesh" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">trimesh</span></a><br><a href="https://github.com/mikedh/trimesh" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(triangulation meshes)</span><br><span style="font-weight:400;font-style:normal">PlyData</span><br><a href="https://github.com/intel-isl/Open3D" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">Open3D</span></a><br><a href="https://github.com/intel-isl/Open3D" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(points cloud)</span><br><a href="https://github.com/rusty1s/pytorch_geometric/tree/master/torch_geometric/transforms" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">pytorch_geometric::transforms</span></a><br><a href="https://nam01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Ffacebookresearch%2Fpytorch3d%2Fblob%2Fmaster%2Fpytorch3d%2Ftransforms%2Ftransform3d.py&data=02%7C01%7Crgudchenko%40aligntech.com%7C32a8348e42e2410150d808d7b05061d2%7C9ac44c96980a481bae23d8f56b82c605%7C0%7C0%7C637171731597790610&sdata=sdja9zW2410ZkbkvcbKow%2FVK3gEzb0TgVJdSGqeGQRA%3D&reserved=0" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">pytorch3D (points cloud, mesh, differentiable)</span></a></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Augmentation</td>
    <td class="tg-0pky">random synchronized transformations pipeline<br>keypoints,<br>normals,<br>masks, heatmaps, bouding boxlabels</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">"No" for general transformation</span><br><span style="font-weight:400;font-style:normal">"Yes"</span><br><span style="font-weight:400;font-style:normal"> </span>for some advanced method</td>
    <td class="tg-7od5">Yes<br>* should also re use 2D for multimodal</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><a href="https://github.com/albumentations-team/albumentations" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">albumentation</span></a><br><a href="https://github.com/albumentations-team/albumentations" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><br><span style="font-weight:400;font-style:normal">(</span><br><a href="https://www.mdpi.com/2078-2489/11/2/125" target="_blank" rel="noopener noreferrer">paper</a><span style="font-weight:400;font-style:normal">)</span><br><span style="font-weight:400;font-style:normal">imgaug</span><br><span style="font-weight:400;font-style:normal">torchvision</span></td>
    <td class="tg-0pky"><a href="https://github.com/poodarchu/Det3D/tree/master/det3d/datasets/pipelines" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">det3D pipelines</span></a><span style="font-weight:400;font-style:normal">(points cloud)</span><br><a href="https://github.com/goodok/fastai_sparse" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">fastai_sparse</span></a><br><a href="https://github.com/goodok/fastai_sparse" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(meshes, points cloud, colors)</span><br><a href="https://github.com/Project-MONAI/MONAI" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">MONAI</span></a><br><a href="https://github.com/Project-MONAI/MONAI" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(volumetric)</span></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Visualisation</td>
    <td class="tg-0pky">fast review<br>compare predictions<br>insights and observations</td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">matplotlib</span></td>
    <td class="tg-0pky"><a href="https://github.com/intel-isl/Open3D" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">Open3D</span></a><br><a href="https://github.com/intel-isl/Open3D" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(points cloud)</span><br><span style="font-weight:400;font-style:normal">plotly</span><br><br><span style="font-weight:400;font-style:normal">export to ply to view in MeshLab</span></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Datasets</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">ready for immediate use</span><br><span style="font-weight:400;font-style:normal">out of box</span></td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">torchvision</span></td>
    <td class="tg-0pky"><a href="https://github.com/NVIDIAGameWorks/kaolin/tree/master/kaolin/datasets" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">kaolin/dataset</span></a><br><a href="https://github.com/rusty1s/pytorch_geometric/tree/master/torch_geometric/transforms" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">pytorch_geometric :: datasets</span></a><br><a href="https://github.com/nicolas-chaulet/torch-points3d" target="_blank" rel="noopener noreferrer"><span style="text-decoration:none">torch-points3d</span></a></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">ModelZoo</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">Encoder, Decodes,</span><br><span style="font-weight:400;font-style:normal">Heads</span><br><span style="font-weight:400;font-style:normal">Unet and other building blocks</span><br><span style="font-weight:400;font-style:normal">with pretrained weigths</span></td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">"No"</span><br><span style="font-weight:400;font-style:normal"> for most feasibility projects and application</span></td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><a href="https://github.com/qubvel/segmentation_models.pytorch" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">qubvel</span></a><br></td>
    <td class="tg-0pky"><a href="https://github.com/nicolas-chaulet/torch-points3d" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">torch-points3d</span></a></td>
    <td class="tg-0pky"></td>
  </tr>
  <tr>
    <td class="tg-0pky">High level scripts for typikle tasks</td>
    <td class="tg-0pky"><span style="font-weight:400;font-style:normal">should work out of box for most typical tasks</span><br><span style="font-weight:400;font-style:normal">non ML engineers also can use</span></td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-7od5">Yes</td>
    <td class="tg-0pky"></td>
    <td class="tg-0pky"><a href="https://github.com/open-mmlab/mmdetection/blob/master/docs/GETTING_STARTED.md" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">mmdetection</span></a><br></td>
    <td class="tg-0pky"><a href="https://towardsdatascience.com/torch-points3d-a-unifying-framework-for-deep-learning-on-point-clouds-94115c0be4fb" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none">torch-points3d</span></a><br><a href="https://towardsdatascience.com/torch-points3d-a-unifying-framework-for-deep-learning-on-point-clouds-94115c0be4fb" target="_blank" rel="noopener noreferrer"><span style="font-weight:400;font-style:normal;text-decoration:none"> </span></a><span style="font-weight:400;font-style:normal">(wandb, hydra )</span></td>
    <td class="tg-0pky"></td>
  </tr>
</tbody>
</table>