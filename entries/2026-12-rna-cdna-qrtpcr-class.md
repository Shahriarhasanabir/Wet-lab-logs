# RNA to cDNA to qRT-PCR class, Molecular Biology Lab

19 December 2026

Today Dr. Jahangir Alam, PI of the Molecular Biology Lab, Islamic University, and Associate Professor in the Department of Biotechnology and Genetic Engineering, took the class on the whole mechanism of how his lab does RNA to cDNA, then agarose gel electrophoresis, PCR, and qRT-PCR. He is a direct lab student of Yoshinori Ohsumi, Nobel laureate in Autophagy.

The first step of the full workflow was preparing YPD broth (yeast extract, peptone and dextrose) at pH 5.5, autoclaving it, and taking 10 mL for culture. Yeast glycerol stock was kept on ice, and a toothpick pick from the stock was used to inoculate the YPD. The culture was incubated overnight in a shaker incubator at 150 rpm and 28-30 °C. Before harvesting, a small sample was taken for OD600 screening, using YPD medium as the blank and mixing 10 µL culture with 990 µL medium for the reading. The culture was in mid-log phase at an OD600 of 0.5-0.7. Cells were collected by centrifugation at 2000-3000 rpm for 4-5 minutes, the supernatant was discarded, and the pellet was used for RNA extraction. For lysis, 1 mL cells and 1 mL TRIzol were taken with acid-washed dry silica beads, vortexed for 30 seconds, cooled on ice, and repeated for 8-10 cycles until the TRIzol became pinkish and cloudy. In the class, RNA was already extracted, and we started from there. Jakia apu, PhD fellow, was assigned to teach us the steps of cDNA synthesis. She showed how the steps works, what is the correct way of this whole step.
Note: She mentioned we don't need to vortex the RNA in rough, we can mix them using pipetting or soft vortex.

Then Hasan bhai showed us how to use the qRT-PCR machine, the Analytik Jena qTOWER³ G, and its qPCRsoft 4 software, with version 5 currently available. He explained why a sequence-specific dye is better than a non-specific dye, what his project on this topic was, what Ct is, and that a comparatively lower Ct shows DNA synthesis crossing the threshold earlier. He also showed the RT-PCR graphs, how to use them and download the figure, the threshold, we use 15 and count below it as noise, and why one peak is better than many peaks.

Today was a short visualization of the whole process. The lab will continue over the next few days, hands-on, and we start working from tomorrow.

## 20 December 2026: cDNA synthesis and the sequence of steps

The hands-on steps that day ran in this order:

1. First, cDNA synthesis in the Applied Biosystems VeritiPro 96-well thermal cycler at 42.0°C. The run was from 12:36 to 1:33 on 20 December 2026.
2. Second, regular thermal PCR.
3. Third, qRT-PCR on the qTOWER.

## What I learned

RNA is unstable at room temperature, so it has to be handled carefully and kept cold. Primers are produced in smaller amounts, because making them in bulk would waste them. A sequence-specific dye is better than a non-specific dye. Ct is the cycle where the signal crosses the threshold, and a comparatively lower Ct means the DNA synthesis crossed earlier. We use 15 as the threshold and count below it as noise. One melting peak is better than many peaks, because one peak means one clean product. I also learned how to read the RT-PCR graphs and download the figure from qPCRsoft.

## 21 December 2026 results

### Basic PCR (Taq) on the VeritiPro

- Instrument: Applied Biosystems VeritiPro
- Run ID: `2026_12_21_114830`
- Heated cover: 105°C
- Reaction volume: 25 µL
- Stage 1: 94°C for 30 s, 1 cycle
- Stage 2: 35 cycles of 94°C for 30 s, 54°C for 30 s, and 72°C for 1 min
- Stage 3: 72°C for 5 min, then a 25°C hold

### qPCR results from the presentation

| Condition | ATG44 Ct | ScMEX67 Ct | No-template control |
| --- | ---: | ---: | --- |
| Heat stress, run 1 | 32.39 | 31.15 | No Ct for either target |
| Heat stress, run 2 | 30.16 | 33.40 | No Ct |
| Without stress | 38.51 | 31.51 | No Ct |

For the without-stress results, the threshold was 57.803.

qPCR program: 95°C for 30 s, then 45 or 40 cycles (as recorded) of 95°C for 5 s and 60°C for 30 s. Detection was FAM 470/520.

### cDNA quality check

The cDNA quality check used a 2% agarose gel with 7 µL ethidium bromide (EtBr). We loaded 5 µL ladder and 10 µL sample and ran the gel at 100 V for 40 min. Amplified bands were seen for ATG44 and ScMEX67 against the 50 bp ladder.

### Interpretation

Using ΔCt = Ct(ATG44) - Ct(ScMEX67), ΔCt was 1.24 in heat stress run 1 and -3.24 in heat stress run 2, compared with 7.00 without stress. This suggests that ATG44 was up under heat stress. However, the ScMEX67 reference Ct also shifted between runs, so this should be interpreted cautiously and an exact fold change should not be claimed as proven from these results alone.

## Photos

![qPCR reaction setup in the biosafety cabinet](../images/qrtpcr-setup-biosafety-cabinet-dec-2026.jpg)

qPCR reaction setup in the biosafety cabinet, 19 December 2026.

![At the laptop beside the qTOWER³ G real-time PCR instrument during software setup](../images/qrtpcr-qtower-g-software-setup-dec-2026.jpg)

At the laptop beside the qTOWER³ G real-time PCR instrument during software setup.

![With the qTOWER³ G real-time PCR instrument](../images/qrtpcr-qtower-g-instrument-dec-2026.jpg)

With the qTOWER³ G real-time PCR instrument, 19 December 2026.

![Applied Biosystems VeritiPro 96-well thermal cycler during cDNA synthesis at 42.0°C](../images/veritipro-cdna-synthesis-dec-2026.jpg)

Applied Biosystems VeritiPro 96-well thermal cycler during cDNA synthesis at 42.0°C, run from 12:36 to 1:33 on 20 December 2026.

![Side view of the Applied Biosystems VeritiPro thermal cycler](../images/veritipro-thermal-cycler-side-dec-2026.jpg)

Side view of the Applied Biosystems VeritiPro thermal cycler, 20 December 2026.
![Applied Biosystems VeritiPro basic PCR Taq run on 21 December 2026](../images/veritipro-basic-pcr-taq-dec-21-2026.jpg)

Applied Biosystems VeritiPro basic PCR (Taq) run, 21 December 2026. Run ID `2026_12_21_114830`.

## Documents

- [Lab note: RNA, cDNA, PCR and qRT-PCR](../docs/lab-note-rna-cdna-pcr-qrtpcr.pdf)
- [Updated corrected lab note](../docs/lab-note-corrected.pdf)
- [qRT-PCR protocol](../docs/qrtpcr-protocol.pdf)
- [RNA isolation, cDNA synthesis and qPCR: complete explanation with reagent roles](../docs/rna-cdna-qpcr-complete-explanation.pdf)

## 23 December 2026

I am very grateful to Jakia apu. She did her best to teach us RNA extraction methods and the other steps, and when I asked for more guidance, she really showed me how all of this is done. I am really glad to be a part of this lab. This is fantastic. I did this multiple times as well as today.

![Upper layer was taken, lower part was discarded](../images/rna-upper-layer-taken-dec-23-2026.jpg)

Upper layer was taken, lower part was discarded.

### What I learned

The upper aqueous layer is taken carefully for RNA, the lower part is discarded, and the interphase must not be disturbed.
