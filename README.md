# Unsupervised Robust Video Based Respiratory Rate Estimation Using Spectral Priors and Divergence Augmented Optical Flow

## Pipeline

![RRCA pipeline](assets/rrca_pipeline.png)

## Abstract

Camera-based respiratory rate estimation removes the need for contact sensors, but supervised methods require synchronised reference waveforms that are rarely available outside the laboratory, the target they learn reflects the sensor used to record it, and their accuracy degrades once the recording conditions differ from those seen during training. This paper presents Respiratory Region Consistency Attention (RRCA), an unsupervised estimator trained without any recorded respiratory reference. Two spectral priors constrain the predicted waveform to a single dominant frequency inside the respiratory band, and a total variation term keeps the attention map spatially coherent, with no term that compares the prediction with a reference. The input is dense optical flow augmented with the flow divergence, which suppresses locally rigid planar motion within the respiratory band and thereby reduces interference that temporal filtering cannot separate, while spatial attention confines the pooling to the thorax. On COHFACE, VRWi, LBRD-IC, and the newly collected In Vehicle Respiratory Rate (IVRR) dataset, RRCA attains MAE of 0.67, 0.82, 3.85, and 2.95 bpm under a single evaluation protocol, the best value of every metric among the methods compared, and changing the unlabelled training source alters the MAE on any test dataset by at most 0.86 bpm. RRCA therefore provides a label free methodology for robust respiratory rate estimation whose accuracy is influenced more by the respiratory evidence in the video than by the provenance of the training data, which makes it well suited to deployment in real world environments.

## Availability

The code, model configurations, and documentation for the IVRR dataset will be released after the paper is accepted.
