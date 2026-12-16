# EEG Digital Signal Processing Project

<img width="1182" height="666" alt="Screenshot 2026-12-16 132606" src="https://github.com/user-attachments/assets/c7c2630c-7465-42f7-8795-0afba83dd5dd" />


My goal was to learn how preprocessing works in EEG data of brainwave recordings. Attached is my presentation below:
https://docs.google.com/presentation/d/1ofACyM2hPDrHVCqYxVyvKI8HHSWYTpWl1ueejXSIEMc/edit?slide=id.p#slide=id.p 

In this prototype, I used and adapted the hu-neuro-pipeline by Alexander Enge (Abdel Rahman Lab, Berlin) available under the MIT License, Copyright 2023. The goal of preprocessing is to clean the EEG signal before analyzing. EEG signals are extremely sensitive and so recordings contain large amounts of noise and interference called artifacts. I used existing neuroscience libraries and an open source EEG Analysis course to implement this. For software, I utilized Python as the main programming language. I also worked with MNE-Python which is an open source library that is designed to process neuroimaging data. 

This study was specifically related to Face Perception. N170 is a type of ERP (Event Related Potential) recorded on an EEG that occurs after about 170 milliseconds of seeing a face related stimuli. N170 is a common neural marker for face recognition. The n stands for negative and there are also other neural markers that can be either negative or positive. Specifically, EEG data matrices are typically channels (electrodes) x timepoints. The array shape of the data is (33, 649216) which is looking at 33 electrode channels from one single person over 649216 time point samples.


Tutorial used attached:
https://colab.research.google.com/drive/1B7gUs6zfn6kRaNnlBlA_76WKNR8orzrG

Complete pipeline:
https://hu-neuro-pipeline.readthedocs.io/en/latest/index.html 

Foundational paper:
Frömer, R., Maier, M., & Abdel Rahman, R. (2018). Group-level EEG-processing pipeline for flexible single trial-based analyses including linear mixed models. Frontiers in Neuroscience, 12, 48.










