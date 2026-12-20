<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner_anim_dark.svg">
  <img src="assets/banner_anim_light.svg" width="100%" alt="ROAR: Random-Order Autoregressive Time Series Forecasting from a Visual Perspective (ICLR 2027)">
</picture>

<div align="center">

[![ICLR 2027](https://img.shields.io/badge/ICLR-2027-337CA8?style=for-the-badge)](https://iclr.cc/) [![arXiv](https://img.shields.io/badge/arXiv-Coming_Soon-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](#) [![Code](https://img.shields.io/badge/Code-Official-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/buzhidaoqusm/ROAR)

**🎉 ROAR has been accepted at ICLR 2027! 🎉**

[Overview](#-overview) · [Main Results](#-main-results) · [Citation](#-citation)

</div>

---

## 🔭 Overview

ROAR is a deep autoregressive (AR) framework for time series forecasting. It folds a time series into an image by its period, encodes the image into visual tokens, and forecasts by generating the future tokens in a **random order**.

<p align="center">
  <img src="assets/FlowChart.png" width="92%" alt="ROAR framework">
</p>

- 🖼️ **AR modeling.** Forecasting is reformulated as random-order AR generation on the time series image, which lets the model learn richer contextual dependencies than a fixed generation order.
- 🔁 **AR training.** A dual-branch pipeline jointly supervises the backbone with **teacher-forcing** and **free-running** signals, which narrows the training–inference mismatch and alleviates error accumulation.
- 📏 **One model, many horizons.** A single 96-step model rolls out autoregressively to longer horizons, up to 2160 steps in our extended tests.

## 📊 Main Results

ROAR is compared with nine recent forecasters under a shared protocol: a 672-step input, a 96-step output window, and autoregressive rolling for longer horizons. We report the average MSE and MAE over the horizons {96, 192, 336, 720}.

<p align="center">
  <img src="assets/main_results.png" width="100%" alt="Main results">
</p>

## 📌 Citation

<details open>
<summary>BibTeX</summary>

```bibtex
@inproceedings{cao2027roar,
  title     = {{ROAR}: Random-Order Autoregressive Time Series Forecasting from a Visual Perspective},
  author    = {Cao, Jiong and Huang, Tian and Lyu, Gengyu and Hou, Chunyi and Zhou, Ziyu and Di, Zikun and Gao, Ruiying},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```

</details>

## 📬 Contact

For questions, please open an issue.
