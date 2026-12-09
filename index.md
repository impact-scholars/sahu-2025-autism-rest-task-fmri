---
title: "Social Cognition in Autism: Predicting Task-Based Neural Activity From Resting State Connectivity"
abstract: |
  Understanding Social Cognition (SC) in Autism Spectrum Disorder (ASD) is challenging due to difficulties in obtaining task-evoked fMRI data. This study developed a predictive model using resting-state fMRI (rs-fMRI) to estimate task-related brain activity in ASD. We trained an Activity Flow Mapping (AFM) model on Typically Developing Controls (TDC) individuals from the Human Connectome Project (HCP) and applied it to ASD rs-fMRI data from the Autism Brain Imaging Data Exchange (ABIDE). While predicted ASD brain activity was not significantly different from social cognition task activations, key social brain regions showed deviations linked to ASD symptoms. Despite limitations, this method demonstrates the potential of using rs-fMRI to predict ASD social task-evoked neural activity, offering a flexible, non-invasive method for future research, diagnosis, and interventions.
summary: |
  **Predicting Brain Activity**

  The brain is like a city, where schools, hospitals, and offices handle different tasks. Scientists usually watch buildings light up during an fMRI scan when people perform specific tasks. We wanted to know the light patterns during social tasks in autism. Instead of using fMRI, we mapped light patterns in neurotypical brains. We then used this map as a template to predict light patterns in autism brains!

  At rest, brain connections stay active, like buildings have power even when no one's inside. We used these rest patterns to guide our predictions.

  **What Did We Find?**

  - Autism brains have the same buildings, but they don't always light up in the same way.
  - Some buildings stayed dark, others lit up unpredictably.

  Our method isn't perfect, but it's a great start! Through this method, we can help understand ASD and develop therapies—one neural road at a time.
acknowledgements: |
  We extend our gratitude to the Impact Scholars Program for providing us with the support and the opportunity that made this work possible. To our mentor— Dr Raul Rodriguez Cruces, your unwavering support, thoughtful insights, and encouragement have been instrumental in shaping this journey.
---

:::{important} Reconstructed paper
This is a reconstruction of a paper originally published on Zenodo. It was converted to this platform without the authors' direct input, and its layout differs from the original. The version of record is at <https://zenodo.org/records/15126444>.
:::

# Introduction

Social cognition (SC)—the ability to understand and predict others' thoughts and emotions—relies on a network of regions, including the medial prefrontal cortex (mPFC), anterior insula, amygdala, Superior Temporal Sulcus (STS), Temporoparietal Junction (TPJ), and Anterior Cingulate Cortex (ACC) [@blakemore2008; @carrington2009]. In Autism Spectrum Disorder (ASD), disrupted connectivity within this social brain network contributes to hallmark social deficits, such as altered Default Mode Network (DMN) connectivity and atypical posterior STS (pSTS) activity during mental state attribution tasks [@hong2019; @kassraianfard2016].

Resting-state fMRI (rs-fMRI) has advanced ASD research by identifying atypical Functional Connectivity (FC) patterns, such as under-connectivity in the DMN and over-connectivity in sensory/salience networks, which correlate with social impairments and repetitive behaviours [@hull2017; @liu2021]. However, task-based fMRI, which directly measures cognitive engagement, faces challenges in ASD due to motion artefacts, sensory sensitivities, and symptom heterogeneity, limiting its applicability [@santana2022].

Emerging evidence suggests that rs-FC can predict task-based activity, bridging gaps where task data is unavailable. Studies in schizophrenia and neurological disorders demonstrate that rs-FC accurately predicts task-evoked activation [@cole2014; @cole2016; @tik2021; @jia2020]. Machine learning approaches, such as BrainSurfCNN, have successfully applied transfer learning to predict task FC from rs-FC across datasets [@ngo2022].

Despite findings linking task-based FC to social and cognitive deficits in ASD, few studies integrate rs-FC with task activations. Given that ASD (Autism Spectrum Disorder) and TDC (Typically Developing Controls) individuals share similar rs-FC patterns [@cherkassky2006; @liu2021], predictive modelling offers a non-invasive, scalable approach to estimate task-specific SC deficits. This study explores Activity Flow Mapping (AFM) to predict ASD task activations using rs-FC, leveraging TDC data as a reference to model ASD-specific connectivity.

# Methods

Resting-state and task-based fMRI data were obtained from the Autism Brain Imaging Data Exchange (ABIDE) and the Human Connectome Project (HCP) Young Adult S1200 release. All analyses were performed using the Automated Anatomical Labeling (AAL) atlas, focusing on 84 cortical regions.

For ABIDE, .1D resting-state time-series data were interpolated and reduced from 116 to 84 ROIs to match HCP parcellation. FC matrices were computed using Pearson correlation for 408 ASD and 475 neurotypical participants. ADI-R communication scores were cleaned and used in behavioral correlation analysis.

HCP task fMRI data were extracted from a Theory of Mind task and reduced to 84 AAL ROIs. Resting-state data (84 × 1200 × 1096) and task activations (84 × 20 × 1096) were processed. FC matrices were computed using both Pearson correlation and multiple regression.

Subject-level FC matrices were computed using both Pearson correlation and multiple regression. Task activations were predicted by modeling each ROI's activation as a weighted sum of all other ROIs, weighted by resting-state FC. Predictions were generated for HCP (within-dataset), and for TDC and ASD participants from ABIDE (cross-dataset). Prediction accuracy was calculated by the Pearson correlation between actual and predicted activations across ROIs for each subject and task. Prediction error maps were computed by subtracting predicted activations from actual HCP activations.

ROI-wise correlations between predicted activations and ADI-R scores were computed for ASD participants. All visualizations were performed using nilearn, matplotlib, and brainspace. All analyses were implemented in Python (version 3.11.12). The full pipeline and notebooks are available at: <https://github.com/Wyw021214/ISP_autism/blob/main/ISP_MindMappers_Final_Micropublication.ipynb>

For more detailed methods, please refer to the supplementary information.

# Results

The actual task-evoked activations from HCP participants ([Figure A1](#fig-brain-regions)) showed robust engagement of frontal and parietal regions. AFM using HCP resting-state data accurately predicted these activations ([Figure A2](#fig-brain-regions)), demonstrating high correspondence. Predictions generated from ABIDE neurotypical resting-state data ([Figure B1](#fig-brain-regions)) moderately approximated HCP task activations, whereas predictions from ABIDE ASD data ([Figure B2](#fig-brain-regions)) were notably weaker and more spatially diffuse. Difference maps ([Figures C1, C2](#fig-brain-regions)) revealed that prediction errors were more pronounced for the ASD group, particularly in frontal and temporal areas. ROI-wise analyses ([Figure D1](#fig-brain-regions)) showed that reduced predicted activation in specific ROIs was associated with higher ADI-R communication impairment scores, suggesting functional relevance of the predicted patterns. Please refer to the supplementary material for further details.

Model accuracy was assessed using Pearson correlations between ABIDE-predicted FCs and ADI-R Communication subscore, yielding significant correlations (p < 0.05). The spin permutation analysis yielded a significant p-value of 0.001, indicating that the observed correlations are unlikely to be due to chance. The regions with the highest positive correlations to ADI-R scores were the right cingulate anterior (r = 0.191, p = 0.00074) and the right temporal middle (r = 0.175, p = 0.00200). In contrast, the left postcentral (r = -0.203, p = 0.00033) and the left frontal inferior orbital (r = -0.213, p = 0.00016) exhibited the highest negative correlations with ADI-R scores.

:::{figure} figures/figure-1.png
:label: fig-brain-regions
:width: 80%
:alt: Panels A.1 to C.2, brain maps in coronal, sagittal and axial views with blue to red colour scales: HCP task activations, HCP task prediction, ABIDE NT and ASD predictions, and the differences of ABIDE NT and ASD predictions from HCP. Panel D.1, a bar chart of the correlation between predicted activation and ADI-R communication score for each of the 84 ROIs, between about -0.21 and 0.18.

**Visualisation of brain regions**

Fig A1. HCP Task activations

Fig A2. HCP task predictions

Fig B1. ABIDE-TDC predictions

Fig B2. ABIDE-ASD predictions

Fig C1. Activation differences ABIDE-TDC and HCP

Fig C2. Activation differences ABIDE-ASD and HCP

Fig D1. Correlation between predicted ABIDE-ASD activations and communication scores
:::

# Discussion

The heterogeneity of ASD and differences in dataset demographics likely influenced results [@gonzalezgadea2014; @lenroot2013].

In our analysis, we identified several key regions with significant correlations to the ADI-R Communication subscore, including the right cingulate anterior (r = 0.191, p = 0.00074), right postcentral gyrus (r = 0.175, p = 0.00200), left postcentral gyrus (r = -0.203, p = 0.00033), and left frontal inferior orbital gyrus (r = -0.213, p = 0.00016). These regions are implicated in networks that play a critical role in the pathophysiology of ASD. The right cingulate anterior and right temporal middle are part of the Default Mode Network (DMN), which is known to exhibit altered connectivity in ASD, particularly in regions involved in self-referential processing and social cognition [@raichle2001; @uddin2013]. The left postcentral gyrus, connected to the salience network, is involved in sensory processing. Dysregulation of this network has been associated with difficulties in attention and social behavior in ASD [@seeley2007; @uddin2013]. The left frontal inferior orbital gyrus, related to executive functions and social behavior regulation, has been linked to impulse control and social interaction difficulties in ASD [@muller2011]. These findings support existing literature on DMN and salience network dysregulation in ASD, suggesting that alterations in these networks may contribute to the social communication impairments observed in the ADI-R subscore.

## Limitations and Future Directions

ABIDE lacks standardized task-based fMRI data tailored to ASD, and suffers from substantial site heterogeneity, noise, and inconsistent acquisition and preprocessing pipelines—factors that undermine the reliability of FC estimates and necessitate reliance on proxy activations like those from HCP, which may not fully capture ASD-specific neural dynamics.

The TD ABIDE predicted activations were conducted to test the robustness and generalisability of the AFM model. Note that the TDC ABIDE predictions did not align with the HCP predictions, suggesting a lack of robustness of the AFM model.

Although AFM allowed us to borrow HCP social‐cognition activations as a transfer‐learning proxy for ABIDE, AFM depends on task contrasts that are unique to the dataset it was trained on, limiting its effectiveness in generalising or transferring predictions to external datasets like ABIDE. As a simple linear mapping of connectivity weights onto task‐evoked activations, AFM lacks the data‐driven optimization of machine‐learning approaches, making it more useful for visualization than for precise prediction. Incorporating more sophisticated frameworks—such as regularized regression, kernel methods, or deep learning—could capture nonlinear patterns and improve accuracy. Nonetheless, AFM remains a noninvasive, scalable first step; future work should leverage higher‐resolution parcellations, ASD‐tailored tasks, and advanced predictive models to refine and validate brain‐behavior inferences in autism.
