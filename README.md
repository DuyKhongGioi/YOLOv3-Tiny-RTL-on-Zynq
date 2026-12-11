# An RTL AI Accelerator for YOLOv3-Tiny Ship Detection in SAR Images on a Zynq-7020

Graduation project report, B.Eng. in Computer Engineering, VNU University of Engineering and
Technology, 2026. It is a project report, not a peer-reviewed paper.

- **Report (10 pages, IEEE format):** [paper/main.pdf](paper/main.pdf)
- **Demo video:** https://www.youtube.com/watch?v=6MuqcDcJdzA

## Summary

The project is a register-transfer-level (RTL) accelerator for a channel-pruned INT8
YOLOv3-Tiny on a ZedBoard (Zynq-7020), and a stand-alone ship detection system for
synthetic aperture radar (SAR) images built on it. Two IP cores do the work in the
programmable logic: PConv2D computes 64 kernels × 3 taps per cycle on 96 DSP slices, and APQ
keeps partial sums on chip and pools and requantizes them on a streaming read path. A
bare-metal software sequencer on the Cortex-A9 prepares the next step while the programmable
logic runs the current one.

## Key results (ZedBoard, 100 MHz)

| Metric | Result |
|---|---|
| Inference time | 168.26 ms per 416×416 image (18.97 GOP/s) |
| Speed-up over the on-board Cortex-A9 | 87.8× |
| Accuracy on SSDD | mAP@0.5 = 0.8607 (INT8, identical bit for bit on the board) |
| Resources | 30,746 LUT, 35,266 FF, 68 BRAM36, 100 DSP |
| Against an HLS YOLOv3-Tiny design on the same board and clock | 1.82× throughput with 60 fewer DSP slices |
| Board power while processing | 3.8 W measured, 5.0 GOP/s/W (1.6× that design) |
| Complete system (SD-card boot, HDMI output) | 3.53 images/s end to end |
| LS-SSDD-v1.0 Sentinel-1 scenes (24,000×16,000 px) | mAP@0.5 from 0.2963 to 0.5225 with domain adaptation |

## Repository contents

- `paper/`: LaTeX source of the report (IEEEtran), figures and bibliography.
  Build with `cd paper && make` (TeX Live with IEEEtran, pgfplots and vntex).
- `paper/notes/facts.md`: every number in the report, with its source in the thesis.

## Code availability

The RTL, firmware, training scripts and the thesis are the property of AICSLab, VNU
University of Engineering and Technology, and are not published here. The figures in the
report are reproduced from the thesis.

## Acknowledgment

The project was supervised by Dr. Nguyễn Kiêm Hùng. The accelerator was developed from the
IP cores of Dương Hữu Trường and the 2D-convolution microarchitecture of Nguyen Kiem Hung and
Tran Quoc Long.
