# MineralPose: Scaling Data for Generalizable Grain Analysis in Rock Thin Sections

<p align="center">
  <a href="https://shipcommander.github.io/MineralPose/">View the project</a> &nbsp; · &nbsp; <a href="https://arxiv.org/pdf/2612.44977">Paper (PDF)</a> &nbsp; · &nbsp; <a href="https://arxiv.org/abs/2612.44977">arXiv:2612.44977</a> &nbsp; · &nbsp; <a href="https://www.insightcore.cn/">InsightCore</a>
</p>

[![MineralPose overview showing grain instance segmentation, the model architecture, and the Mineral-Inst data flywheel](assets/overview.png)](https://shipcommander.github.io/MineralPose/)

## Abstract

Grain size analysis of rock thin sections helps reconstruct sediment transport and depositional environments and assess reservoir properties. Automated analysis depends on identifying individual grains and measuring their geometry accurately. Although geoscientists have acquired large collections of thin-section images, the cost of manual annotation and the lack of systematic data management limit their use in training models that generalize across regions. We developed a four-stage data flywheel that integrates model-assisted annotation, few-shot domain adaptation, manual correction, and the return of corrected examples to the training set. Each model update helps annotators process the next batch of images. Through this workflow, we developed MineralPose, a lightweight instance segmentation model designed for accurate grain delineation and efficient iteration, and built Mineral-Inst, a dataset of 48,000 thin-section images and 8.267 million grain masks spanning multiple lithologies. Across 13 held-out sources, increasing the training set tenfold improved mean mask average precision by 12.34 percentage points, about 2.4 times the gain from a 23-fold increase in model parameters at the same number of training epochs. The smallest model trained on 5,000 images outperformed the largest model trained on 1,000 images on every source. Increasing the training set also improved performance across four segmentation architectures. The resulting grain masks support quantitative analysis of grain size distributions, sorting, shape, and orientation. These results highlight the value of systematically collecting and reusing diverse geological data to improve generalization across regions.

## BibTeX

```bibtex
@misc{zhang2026mineralposescalingdatageneralizable,
  title         = {{MineralPose}: Scaling Data for Generalizable Grain Analysis in Rock Thin Sections},
  author        = {Kaiqiang Zhang and Chengwu Xu and Xinming Wu and Haitao Xue and Huan Fan},
  year          = {2026},
  eprint        = {2612.44977},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.44977}
}
```
