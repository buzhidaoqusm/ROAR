<div align="center">

# <img src="assets/icon.png" height="32" alt=""> ROAR: Random-Order Autoregressive Time Series Forecasting from a Visual Perspective

</div>

## Introduction

ROAR is a deep autoregressive (AR) framework for time series forecasting.

- **AR modeling.** ROAR folds a time series into an image by its period and reformulates forecasting as **random-order AR generation** on the time series image.
- **AR training.** A **dual-branch** pipeline jointly supervises the backbone with teacher-forcing and free-running signals, which narrows the training–inference mismatch and alleviates error accumulation.

<p align="center">
  <img src="assets/FlowChart.png" width="85%" alt="ROAR framework">
</p>

## Main Results

ROAR is compared with nine recent forecasters under a shared protocol: a 672-step input, a 96-step output window, and autoregressive rolling for longer horizons. We report the average MSE and MAE over the horizons {96, 192, 336, 720}.

<p align="center">
  <img src="assets/main_results.png" width="100%" alt="Main results">
</p>

## Citation

```bibtex
@inproceedings{cao2027roar,
  title     = {{ROAR}: Random-Order Autoregressive Time Series Forecasting from a Visual Perspective},
  author    = {Cao, Jiong and Huang, Tian and Hou, Chunyi and Zhou, Ziyu and Di, Zikun and Gao, Ruiying and Lyu, Gengyu},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```

## Contact

For questions, please open an issue.
