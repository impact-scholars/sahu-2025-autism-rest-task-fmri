---
title: Supplementary Material
numbering:
  figure:
    enumerator: S%s
---

```{raw:typst}
#set heading(numbering: none)
#counter(figure.where(kind: "figure")).update(0)
#set figure(numbering: "S1")
```

# Datasets

## Human Connectome Project- Young Adult

We utilised the Human Connectome Project-YoungAdult (HCP-YA) 1200 release [@barch2013], which was preprocessed using the Automated Anatomical Labeling (AAL) Atlas. The ATLAS initially had 116 ROIs which were reduced to 84 ROIs. We used all subjects' resting state and social cognition (mental) task fMRI data.

We focused on the social cognition task (also referred to as the Theory of Mind task), in which participants watched short (~20-second) video clips depicting geometric shapes (e.g., triangles, squares) interacting in ways that implied intentionality. After each clip, participants were asked to judge whether the interaction was meaningful—i.e., suggestive of mental states—or appeared random. This task was adapted from the original animations designed by {cite:t}`castelli2002`, which have been widely used to probe theory of mind and mentalizing processes.

## Autism Brain Imaging Data Exchange (ABIDE)

ABIDE provided structural, functional fMRI data, and behavioral data from 539 individuals with ASD and 573 typical controls collected from different sites worldwide. We utilized the functional data from the individuals with ASD through the preprocessed connectome project. We acquired ASD-only preprocessed data using the CPAC pipeline with the filt_global strategy and the roi_aal derivative, which provides region-of-interest (ROI) time series data based on the AAL atlas [@cameron2013].

# ABIDE Preprocessing and Data Analysis

ABIDE preprocessing involved removing ROIs 85 to 116 to ensure the final dataset contained 84 ROIs, matching the HCP atlas format for consistency.

For the analysis, we averaged the SOCIAL_MENTAL task activations across the two conditions and across all subjects in the HCP dataset. This resulted in a single average activation vector of shape (84,), which was then applied uniformly across all ABIDE subjects to predict their activations using their functional connectivity (FC) matrices.

In terms of predictive methods, two approaches were tested. Both methods attempted to use the HCP task contrasts as a proxy to apply to the ABIDE data. In Method 1, we applied a shared average activation vector across ABIDE subjects. In Method 2, we attempted to learn a linear model on the HCP data by training a ridge regression model for each ROI using the functional connectivity profiles of the other ROIs. However, Method 2 produced poorer prediction accuracy and lower correlation with the actual HCP data compared to Method 1. Consequently, Method 1 was selected and continued for the ASD dataset analysis.

## ADI-R Scores

Autism Diagnostic Interview-Revised (ADI-R) scores are standardized, semi-structured caregiver interviews used to assess developmental history and symptom severity in individuals with autism. The ADI-R focuses on three core domains: social interaction, communication and language, and restricted and repetitive behaviors [@lord1994].

In this study, we extracted ADI-R verbal scores for ABIDE subjects with available phenotypic data and matched them to corresponding predicted regional activations. For each of the 84 brain regions (ROIs), we computed Pearson correlation coefficients between the predicted activations and ADI-R communication scores across subjects. ROIs with p-values below 0.05 were considered statistically significant, and we visualized ROI-wise correlations to identify brain regions where predicted activity was most strongly associated with symptom severity.

Model accuracy was assessed by examining how well the predicted functional connectomes from the social cognition task corresponded to individual differences in phenotypic data (e.g., ADI-R scores), rather than directly comparing predicted and actual activation values. This approach provides an indirect validation of the model's ability to capture relevant brain-behavior relationships.

# Predicted ASD ROIs - Correlations with ADI-R Scores and p-values

Frontal Inferior Orbital Left (ROI 55) - r = -0.213, p = 0.00016\
Postcentral Left (ROI 29) - r = -0.203, p = 0.00033\
Cingulate Anterior Right (ROI 24) - r = 0.191, p = 0.00074\
Postcentral Right (ROI 30) - r = 0.175, p = 0.00200\
Heschl's Gyrus Left (ROI 52) - r = 0.173, p = 0.00218\
Frontal Superior Orbital Left (ROI 18) - r = -0.166, p = 0.00339\
Frontal Middle Left (ROI 4) - r = -0.169, p = 0.00278\
Fusiform Right (ROI 73) - r = 0.167, p = 0.00316\
Frontal Inferior Triangular Left (ROI 7) - r = -0.160, p = 0.00475\
Temporal Inferior Left (ROI 70) - r = 0.154, p = 0.00660\
Frontal Superior Right (ROI 80) - r = 0.152, p = 0.00742\
Frontal Superior Orbital Right (ROI 14) - r = 0.150, p = 0.00830\
Frontal Middle Right (ROI 1) - r = 0.143, p = 0.01164

# Detailed Figure Description

Strong task-related activations appeared in medial frontal, bilateral visual and motor, and orbitofrontal regions in the HCP dataset \[[Fig. A1](#fig-brain-regions)\]. Predicted task activations in HCP appeared to be qualitatively similar to actual task predictions \[[Fig. A2](#fig-brain-regions)\]. While both HCP and ABIDE-TDC(Typically Developing Controls) showed similar regional activations, however, the ABIDE activations were more diffuse in lateral regions \[[Fig. B1](#fig-brain-regions)\]. The ABIDE-ASD activations showed predictions in bilateral temporal regions, medial frontal cortex and right parietal and ventral occipital regions \[[Fig B2](#fig-brain-regions)\]. The brain activations in bilateral occipital cortex, ventral medial prefrontal cortex and left parietal cortex suggest ABIDE-TDC predictions failed to fully capture task-evoked increases in these regions. While precuneus, posterior cingulate and parts of cerebellum showed stronger activations in ABIDE-TDC as compared to HCP dataset \[[Fig C1](#fig-brain-regions)\]. In [Fig C2](#fig-brain-regions), we found the medial prefrontal cortex, right temporal and bilateral parietal cortex, often implicated in social cognition, were underpredicted in ABIDE-ASD in comparison to HCP, while precuneus, temporal poles and cerebellum were overpredicted. ROIs 31, 56 and 26 indicated strongest negative correlations suggesting higher activation leading to better communication scores, while ROIs 24, 19 and 71 indicated positive correlations suggesting higher activations leading to worse communication scores \[[Fig D1](#fig-brain-regions)\].

**GitHub Repository:** <https://github.com/Wyw021214/ISP_autism/blob/main/ISP_MindMappers_Final_Micropublication.ipynb>
