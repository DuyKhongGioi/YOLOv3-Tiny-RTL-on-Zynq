# Facts used in the report

Every number in `main.tex` comes from the author's thesis (Vietnamese, 2026). Paths are relative to
the thesis source folder `file_thesis_book/`, which is not part of this repository. Labels are the
LaTeX labels in those files. Board numbers are measured on the ZedBoard (xc7z020clg484-1) unless noted.

## Platform and tools — `thesis_draft/chap3/ch3_nentang.tex`, `chap6/ch6_ghepnoi.tex`
| Fact | Value | Source |
|---|---|---|
| Board / device | ZedBoard, xc7z020clg484-1 | ch3, ch8 `tab:bts_nentang` |
| CPU | Cortex-A9, 666.67 MHz, 512 MB DDR3 | ch3, ch6 `sec:gn_xung` |
| PL clock | 100 MHz (FCLK0 = 33.333 MHz × 30 / 10) | ch6 `eq:gn_xung` |
| PL resources | 53,200 LUT, 106,400 FF, 140 BRAM36 (630 KB), 220 DSP48E1 | ch3, ch9 `tab:ht_tainguyen` |
| Tools | Vivado/Vitis 2021.2 (default strategy), XSim, arm-none-eabi-gcc 10.2.0 -O2 | ch3 |
| DSP packing | (w_a·2^k + w_b)·x; N_DSP = M/2; 220 DSP → ≤ 440 MAC/cycle; k = 16, w_b x = P[15:0], w_a x = P[31:16] + P[15] | ch3 `eq:nt_goi`, `eq:nt_dsp`; ch4 `eq:pconv_tach` |
| Tiling | N_tasks = ⌈Cout/To⌉⌈Hout/Ty⌉⌈Cin/Ti⌉ | ch3 `eq:nt_soviec` |

## CPU baseline — `thesis_draft/chap1/ch1_gioithieu.tex`
| Fact | Value | Source |
|---|---|---|
| CPU-only time per 416×416 image | 14,777 ms (14,777.15 in ch8 plot) | ch1; ch8 `fig:bts_cpu` |
| Share of 13 conv layers (incl. Leaky ReLU, requant, pool) | 14,766 ms = 99.9 % | ch1 |

## Data and model — `thesis_draft/chap2/ch2_huan_luyen.tex`, `chap1/ch1_gioithieu.tex`
| Fact | Value | Source |
|---|---|---|
| SSDD train / test | 928 images, 2,041 ships / 232 images, 546 ships | ch2 `tab:hl_ssdd` |
| Median image size | 500×332 (train), 500×334 (test) | ch2 `tab:hl_ssdd` |
| Median ship length | 36 px (train), 38 px (test); 42 % / 44 % below 32 px | ch2 `tab:hl_ssdd` |
| Input | 416×416×4: grey image ×3 + binary land–sea mask (SL-SSDD, 0 land, 255 sea) | ch2 |
| Anchors 13×13 | 22×75, 97×50, 51×151 | ch2 |
| Anchors 26×26 | 14×16, 11×39, 35×30 | ch2 |
| Training | CIoU ×3.5; BCE, ×10 for no-object; AdamW lr 3e-4, wd 1e-4; 3 warm-up epochs; 150 epochs; batch 16 | ch2 `tab:hl_cauhinh` |
| Pruning score | s_j = γ_j·‖W_j‖₁; kept channels rounded down to a multiple of 16 | ch2 `eq:hl_diem` |
| MACs | 2,749.5 M → 1,596.3 M (−41.9 %) | ch2 `tab:hl_cattia` |
| Parameters | −64.6 % | ch2 |
| INT8 weights | 8.27 MB → 2.93 MB | ch2 |
| Pruned layers (C_out) | L5 256→192, L6 512→256, L7 1024→512, L8 256→192, L9 512→256, L12 256→192 | ch2 `tab:hl_cattia` |
| Per-layer MACs (M), orig/pruned | L1 99.7/99.7, L2 199.4/199.4, L3 199.4/199.4, L4 199.4/199.4, L5 199.4/149.5, L6 199.4/74.8, L7 797.4/199.4, L8 44.3/16.6, L9 199.4/74.8, L10 2.8/1.4, L11 5.5/4.2, L12 598.1/373.8, L13 5.5/4.2 | ch2 `tab:hl_cattia` |
| Quantization | symmetric INT8, weights per output channel, activations at the 99.999th percentile | ch2 |
| Requantization | R = M_o·2^(−31−n), 2^30 ≤ M_o < 2^31; L10, L13 kept at 16 bit (shift n−8, clamp ±32767) | ch2 `eq:hl_requant` |
| Leaky ReLU slope | 0.125 = 2^−3 | ch1 |
| Output tensors | 13×13 and 26×26, 32 channels (18 used = 3 anchors × 6) | ch1 |
| Accuracy chain (mAP@0.5, thr, P, R) | FP32 0.8983, 0.81, 88.61 %, 89.74 %; pruned 0.8755, 0.89, 83.11 %, 90.11 %; INT8 0.8607, 0.90, 85.23 %, 87.73 % | ch2 `tab:hl_chuoi` |
| Workload | 3.19 GOP (pruned), 5.50 GOP before pruning | ch8 `tab:bts_mang` |

## PConv2D — `thesis_draft/chap4/ch4_pconv2d.tex`
| Fact | Value | Source |
|---|---|---|
| Base | Hung & Long 2023 (1 image × 1 kernel, 1 MAC); DHT 2024 IP (INT8, 32-bit sums, 2 MACs, weights over AXI4-Lite) | ch4 `sec:pconv_chucnang` |
| Extensions | 64-kernel array × 3 taps/cycle; up to 4 input-channel lanes + groups adder; ping-pong weight buffer loaded by DMA | ch4 |
| Session | one START: strip of B rows, P_in ∈ {1,2,4}, ≤ 64 kernels, K ∈ {1,3}; M = B·W_o points | ch4 |
| MAC array | 4 groups × 16 kernels; MAC cell = 2 kernels, 3 DSP48E1; 96 DSP; 20-bit accumulators | ch4 `fig:pconv_mac` |
| Timing | N_group = ⌈K²/3⌉ = 3 cycles per point; FSM IDLE/CLEAR/WAIT/PRIME/RUN/DRAIN/DONE | ch4 |
| Weight buffer | 2 banks × 64×9×8 bit (576 B); shadow → active at START; 1 byte/cycle | ch4 |
| Groups adder | P_in = 2 → 32 sums; P_in = 4 → 16 sums | ch4 |
| P_in per layer | L1 = 4, L2 = 2, others 1 | ch4 header; ch8 `sec:bts_dongop` |

## APQ core — `thesis_draft/chap5/ch5_featuremem.tex`
| Fact | Value | Source |
|---|---|---|
| Base | DHT 2024 PU_Array (2 accumulators, image buffer, in-memory requant, max-pool) | ch5 `sec:fm_chucnang` |
| Image buffer | 2048 × 32 bit, word valid when address < W_p | ch5 |
| Psum banks | 64 × (1024 × 32 bit), one RAMB36 each | ch5 |
| Regions | L7: 8 groups → 2 passes × 4 regions of 169 words; bank holds ≤ 6 regions | ch5; ch7 |
| Max-pool line buffer | 256 × 32 bit; W ≤ 256 (split, SAME), (H/2)(W/2) ≤ 256 (dual) | ch5 `fig:fm_maxpool` |
| Requantizer | 11-stage pipeline; 32×32 multiply on 4 DSP48E1; 64-entry (M_o, n) table; 256-entry LUT (L5, L11) | ch5 `sec:fm_luongtu` |

## Firmware — `thesis_draft/chap7/ch7_firmware.tex`
| Fact | Value | Source |
|---|---|---|
| Schedule model | T_nt = Σ(a+c+b); T_cl = a_1 + Σ(c_i + max(b_i, a_{i+1})); T ≥ a_1 + Σ(c_i + b_i) | ch7 `eq:fw_nt`, `eq:fw_cl`, `eq:fw_canduoi` |
| Example | a = (5,6,4), b = (10,3,8), c = 1 → 39 / 30 / 29 | ch7 `fig:fw_hailich` |
| Steps per image | 7,810 = 294 pass starts + 7,207 sessions + 309 read commands | ch7 `sec:fw_lietke` |
| Enumerators | regular L1–L5, L12; keep-input L6, L7, L9; packed three-channel L8, L10, L11, L13 | ch7 |
| Packed 1×1 strip | n_p ≤ 509 points; L8 (512 in) and L10 (256 in) not divisible by 3 | ch7 |

## Accelerator results — `thesis_draft/chap8/ch8_danhgia_bts.tex`
| Fact | Value | Source |
|---|---|---|
| Latency | 168.26 ms per image (5.94 images/s) | ch8 `tab:bts_tocdo` |
| Throughput | 3.19 GOP / 168.26 ms = 18.97 GOP/s | ch8 |
| Peak, utilization | M = 192, 38.4 GOP/s, η = 49.4 % | ch8 `eq:bts_hieusuat` |
| Resources | 30,746 LUT, 35,266 FF, 68 BRAM36, 100 DSP | ch8 `tab:bts_khoi` |
| Per block (LUT/FF/BRAM/DSP/W) | PConv2D 9,946/14,560/0/96/0.055; APQ 16,347/14,683/66/4/0.265; DMA+switch 1,525/2,245/2/0/0.006; interconnect 2,928/3,778/0/0/0.024 | ch8 `tab:bts_khoi` |
| Power (Vivado) | accelerator PL 0.350 W; PS7 1.542 W; static 0.168 W; on-chip 2.061 W | ch8 `sec:bts_congsuat` |
| Timing | WNS +0.194 ns, WHS +0.017 ns at 100.00 MHz | ch8, ch9 |
| vs. Yu | 3.16× faster; 1.74× lighter network; 1.82× GOP/s = 1.33 (peak) × 1.36 (utilization); −60 DSP, −24.5 BRAM | ch8 `eq:bts_yu` |
| vs. Adiono | 52.16/18.97 = 2.5 × 0.656 × 1.676 = 2.75; at 100 MHz: 302 ms, 20.9 GOP/s = 1.10×, 2.42× DSP | ch8 `eq:bts_adiono` |
| vs. Calì | 168.26/6.07 = 10.4 × 2 × 1.33 = 27.7 | ch8 `eq:bts_cali` |
| Utilization by group (array busy) | L3,L4,L5,L12 81–89 %; L6,L7,L9 56 %; L1,L2 30–65 %; 1×1 11–24 %; whole 64.3 % | ch8 `tab:bts_lop` |
| L1 + L2 | about one third of inference time, < one fifth of workload | ch8 |
| CPU baselines | Cortex-A9 14,777 ms; Ryzen 5 5500U 1 core C -O2 952 ms; PyTorch 2.4 INT8 1 core 58 ms | ch8 `fig:bts_cpu` |
| Ratios | 87.8× (A9), 5.66× (laptop C), 2.90× slower than PyTorch; 190 ops/cycle = 13.8× PyTorch | ch8 |
| Ablation | 267.07 ms (3.74 img/s) → 168.26 ms (5.94 img/s); −98.81 ms, −37.0 %, 1.59× | ch8 `tab:bts_dongop` |
| Comparison table | Yu, Calì, Ghost-YOLOS, OSCAR-RT, Adiono columns (below) | ch8 `tab:bts_mang`, `tab:bts_nentang`, `tab:bts_tocdo`, `tab:bts_congsuat` |
| Laptop clock | Ryzen 5 5500U, about 4.0 GHz | ch8 `sec:bts_cpu` |

### Comparison table values (Yu / Calì / Ghost-YOLOS / OSCAR-RT / Adiono / this work)
| Row | Values | Source |
|---|---|---|
| Network | YOLOv3-Tiny / pruned YOLOv3-Tiny, one head / YOLOv3, GhostNet backbone / SqueezeNet, YOLOv2 head / YOLOv3-Tiny / channel-pruned YOLOv3-Tiny | ch8 `tab:bts_mang` |
| Input | 416²×3 / 416²×3 / 416²×3 / 416²×1 / 448²×3 / 416²×4 | ch8 `tab:bts_mang` |
| Precision | 16-bit fixed / 4-bit, first and last layer weights 8-bit / 16-bit dynamic fixed / W4, A3 / INT8 / INT8, output layers INT16 | ch8 `tab:bts_mang` |
| Workload (GOP) | 5.56 / 0.31 / 8.41 / 1.59 / 6.31 / 3.19 | ch8 `tab:bts_mang` |
| Device | xc7z020clg484-1 / xc7z020clg400-2 / xc7z020 / xc7vx690t / xczu3eg (Ultra96 V2) / xc7z020clg484-1 | ch8 `tab:bts_nentang` |
| Design entry | HLS / FINN / Verilog, HLS / HLS / — / RTL (VHDL) | ch8 `tab:bts_nentang` |
| PL clock (MHz) | 100 / 200 / 150 / 250 / 250 / 100 | ch8 `tab:bts_nentang` |
| LUT | 25,900 / 41,605 / 36,528 / 132,958 / 27,300 / 30,746 | ch8 `tab:bts_nentang` |
| FF | 46,700 / 49,049 / 30,252 / 239,103 / 38,500 / 35,266 | ch8 `tab:bts_nentang` |
| BRAM36 | 92.5 / 138 / 84 / 311 / 124 / 68 | ch8 `tab:bts_nentang` |
| DSP | 160 / 204 / 113 / 1,986 / 242 / 100 | ch8 `tab:bts_nentang` |
| Latency (ms) | 532 / 6.07 / 320 / 4.1 / 121 / 168.26 | ch8 `tab:bts_tocdo` |
| Throughput (GOP/s) | 10.45 / 50.6 / 26.28 / 389 / 52.16 / 18.97 | ch8 `tab:bts_tocdo` |
| Peak (GOP/s) | 28.8 / — / 32.4 / — / 63.0 / 38.4 | ch8 `tab:bts_tocdo` |
| MAC utilization | 36.3 % / — / 81.1 % / — / 82.8 % / 49.4 % | ch8 `tab:bts_tocdo` |
| GOP/s per DSP | 0.065 / 0.248 / 0.233 / 0.196 / 0.216 / 0.190 | ch8 `tab:bts_tocdo` |
| Power (W) | 3.36 board / 3.358 Vivado / 2.982 Vivado / 4.4 dynamic / 4.26 (method not stated, most figures from Vivado) / 2.061 Vivado | ch8 `tab:bts_congsuat` |
| GOP/s/W | 3.11 / 15.07 / 8.81 / 88.4 / 12.24 / 9.21 | ch8 `tab:bts_congsuat` |
| Energy per image (J) | Adiono 0.515; this work 0.347 | ch8 `tab:bts_congsuat` |

### Comparison discussion — ch8 `sec:bts_dotre`, `sec:bts_congsuat`
| Fact | Value |
|---|---|
| Yu | pads 1×1 kernels to 3×3 (one ninth of DSPs useful); driver waits for every IP before the next pass; partial sums to DDR when input channels exceed the IP |
| Adiono | one 512-bit instruction per layer, all 13 in BRAM, runs the network without CPU restarts; 126 MAC/cycle on 242 DSP |
| Calì | FINN dataflow, all weights in BRAM; removed upsampling and concatenation, filters of each layer cut to one fifth; four 4-bit multiplications per DSP48E1 |
| OSCAR-RT | 244 images/s at 250 MHz on a chip with 16.4× the DSPs of the xc7z020; dataflow, weights on chip |
| Ghost-YOLOS | 1.39× this throughput with a lower peak; 81.1 % utilization |
| Power | lowest of the Vivado-based three: −31 % (Ghost-YOLOS), −39 % (Calì), −52 % (Adiono); efficiency 25 % below Adiono, 39 % below Calì; 0.347 J vs 0.515 J per image, network 1.98× lighter |

## Complete system — `thesis_draft/chap9/ch9_hethong.tex`
| Fact | Value | Source |
|---|---|---|
| With HDMI chain | 33,644 LUT (63.2 %), 40,422 FF (38.0 %), 73.5 BRAM (52.5 %), 100 DSP (45.5 %); +2,898 LUT, +5,156 FF, +5.5 BRAM, +0 DSP | ch9 `tab:ht_tainguyen` |
| Per image (232 test images) | 283.57 ms average (237.52–342.33) = 3.53 images/s | ch9 `tab:ht_dotre` |
| Breakdown | preprocessing 105.51 ms (37.2 %); inference 168.69 ms (59.5 %) = PL 129.27 + CPU 39.42; decode, NMS, draw 9.35 ms (3.3 %) | ch9 `tab:ht_dotre` |
| Display | confidence threshold 0.80; 1280×720 at 60 Hz, 74.25 MHz pixel clock; ADV7511, YCbCr 4:2:2 | ch9 |
| Boot file | BOOT.BIN 8.9 MB (FSBL, bitstream, firmware) | ch9 `fig:ht_boot` |
| Board power | S0 2.1, S1 3.5, S2 3.8 W (±0.3 W); 10 mΩ shunt on the 12 V input, header J21; ten readings per state | ch9 `tab:ht_congsuat` |
| Power states | S0: nothing loaded, PL not configured; S1: booted from SD, idle, HDMI on; S2: processing the 232 test images | ch9 `tab:ht_congsuat` |
| Run of 232 images | about 88 s, inference 44 %; S2 − S1 = 0.33 W | ch9 `sec:ht_congsuat` |
| HDMI chain | VDMA with two frame buffers; firmware draws into the hidden one, then swaps; only rgb2ycbcr422 is custom, five blocks are stock IP | ch9 `sec:ht_hdmi` |
| Preprocessing | decode image and mask, letterbox, quantize | ch9 `tab:ht_dotre` |
| Efficiency | 3.8 W × 168.26 ms = 0.64 J/image; 18.97/3.8 = 5.0 GOP/s/W; Yu 3.36 W, 3.11 GOP/s/W → 1.6×; worst case 4.2 W, 4.5 GOP/s/W → 1.4× | ch9 `sec:ht_congsuat` |

## Large scenes (LS-SSDD-v1.0) — `thesis_draft/chap12/ch12_canhlon_gop.tex`
| Fact | Value | Source |
|---|---|---|
| Scene | 24,000×16,000 px = 384 Mpx = 2,219× a 416 image; 15 Sentinel-1 scenes, 10 m; 01–10 train, 11–15 test, 2,378 ships | ch12 `sec:cl_baitoan` |
| Ship length | 22 px median (vs 36 px on SSDD) | ch12 |
| Gamma | r = 255(v/255)^g, g = ln(24/255)/ln(m/255); m = 84 → g = 2.128 | ch12 `eq:nensang` |
| Tiles | S = 512, T = 448, overlap 64; 54×36 = 1,944 tiles; core rule; scene NMS IoU 0.30 | ch12 `sec:cl_luoi` |
| Screening gate | skip tile if max < θ = m + 3σ_s, clamped to [m+1, 254] | ch12 |
| Post-filters | CFAR (I_max − μ)/σ ≥ 4; s_h/σ ≥ 8/5; 12-px ring, 2-px guard; thresholds fixed on scene 01 | ch12 `sec:cl_cfar` |
| Domain adaptation | 4,995 tiles (1,598 hard negatives) + 2× SSDD train = 6,851 samples; 60 epochs SGD Nesterov, lr 2e-4 cosine | ch12 `sec:dg_ketqua` |
| Cross-domain mAP@0.5 | SSDD: original 0.8607, adapted 0.7290; LS-SSDD: original 0.2963, adapted (+filters) 0.5225 | ch12 `tab:dg_matran` |
| Per scene mAP@0.5 (orig → system) | 11: 0.2226→0.4926; 12: 0.2831→0.5616; 13: 0.3741→0.5239; 14: 0.4329→0.5889; 15: 0.1686→0.4456 | ch12 `tab:dg_nam` |
| mAP@0.5:0.95 | 0.0731 → 0.1724 (+135.8 %); mAP@0.5 +76.4 % | ch12 |
| Pipeline ablation | 0.2286 / 0.2489 / 0.2963 / 0.4487 / 0.4961 / 0.5225; mAP@0.5:0.95 0.0581 / 0.0618 / 0.0731 / 0.1428 / 0.1609 / 0.1724; FA 1,109 / 2,097 / 943 / 1,468 / 894 / 731; FA rate 46.3 / 55.7 / 36.4 / 42.7 / 32.8 / 28.8 %; row 1 = original weights, no power curve, all-water mask | ch12 `tab:dg_dongop` |
| Derived | 0.5225 / 0.2286 = 2.29×; adaptation +0.1524 (0.4487 − 0.2963) | from the row above |
| Otsu mask | water if the local mean or standard deviation does not exceed the Otsu threshold of that feature | ch12 `sec:cl_tienxuly` |
| SSDD resolution | 1–15 m | ch12 |
| Tiles past the gate | 558 (scene 12) to 1,493 (scene 15); SD reads + preprocessing 54–65 % of the time | ch12 `tab:cl_thoigian` |
| Groups (thr 0.30 / 0.90) | offshore 1,495 ships: overlap 97.5 %, R 84.9 %, P 32.8 % / R 80.5 %, P 73.2 %; inshore 883: 64.4 %, 42.7 %, 9.1 % / 34.7 %, 34.2 % | ch12 `tab:dg_ba` |
| Time per scene | 307–570 s, mean 461.8 s (SD read 139.7, preprocessing 122.5, inference 186.9, other 12.7); 1,108 tiles; 2.40 tiles/s vs 5.93 tiles/s accelerator; 168.7 ms inference per tile | ch12 `tab:cl_thoigian` |
| Misses (thr 0.30) | offshore: 13.6 % mislocated, 1.4 % missed; inshore 22.2 %, 35.1 % | ch12 `tab:dg_chandoan` |
| IoU sensitivity | IoU = (a−d)²/(2a² − (a−d)²); d = 5: 0.43 (a = 22), 0.59 (a = 36) | ch12 |

## Other derived values and future work
| Fact | Value | Source |
|---|---|---|
| Accuracy changes | −0.0228 (pruning), −0.0148 (INT8), −0.0376 in total = 4.2 % of 0.8983 | from ch2 `tab:hl_chuoi` |
| Training augmentation | horizontal/vertical flip, 90° rotation, affine (scale, shift, ±15° rotation) | ch2 `tab:hl_cauhinh` |
| PL share of inference (system) | 129.27 / 168.69 = 77 % | ch9 `tab:ht_dotre` |
| Real time | 30 images/s ⇒ about 96 GOP/s, 2.5× the 38.4 GOP/s peak | `chapters/07_ket_luan.tex` |
| Future work | pipelined Input_Loader (L1 needs three reads per column, stalls; up to 9 taps/cycle); preload the commands of the whole network like Adiono's 13 instructions; parameterized hardware + generator that emits layer order; inshore training samples | `chapters/07_ket_luan.tex` |
| APQ pair-max | L1–L4: horizontal half of 2×2 pooling on the bank write port in the last session of a pass; vertical half on the read path | ch5 `sec:fm_gop` |
| Requantizer LUT | used for L5 (raw values only) and L11, outputs that enter the L12 concatenation | ch5 `sec:fm_luongtu` |

## Verification
| Fact | Source |
|---|---|
| Reference model executes the same integer operations → bit-exact with hardware | ch2 |
| CPU-only path on the board and C code on the laptop give results bit-identical to the accelerator | ch8 `sec:bts_cpu` |
| RTL simulated with XSim; waveforms traced cycle by cycle | ch3; ch4/ch5 waveform figures |

## Figures (all from the thesis)
| Report figure | Thesis file |
|---|---|
| overview.pdf | `thesis_draft/figs/chap7/f7_7_ungdung.pdf` |
| network.pdf | translated from `thesis_draft/figs/chap1/YOLOV3TINY_KIEN_TRUC.tex` |
| pconv2d.pdf | `thesis_draft/figs/chap4/f4_1_sze.pdf` |
| apq.pdf | `thesis_draft/figs/chap5/f5_1_sze.pdf` |
| soc.pdf | `thesis_draft/figs/chap6/System_BD.pdf` |
| schedule.pdf | `thesis_draft/figs/chap7/f7_2_hailich.pdf` |
| system_photo.jpg | `thesis_draft/figs/chap9/he_thong_anh_that.jpeg` (downscaled) |
| ls_*.jpg (PNG converted to JPEG, quality 92) | `thesis_draft/figs/chap12/kq_ls14_khoi.png`, `kq_ls11_bo.png` |
| ssdd_000229*.{jpg,png} | `thesis_draft/figs/chap2/000229.jpg`, `000229_mask.png` (SSDD / SL-SSDD) |
