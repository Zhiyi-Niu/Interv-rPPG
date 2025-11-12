# Intervention-Based Self-Supervised Learning: A Causal Probe Paradigm for Remote Photoplethysmography (Interv-rPPG)

Abstract:

Remote photoplethysmography (rPPG) enables convenient non-contact physiological measurement. Existing Self-Supervised Learning (SSL) methods commonly fall into a correlation trap: they tend to learn the most dominant periodic signals in the data, such as high-energy motion or illumination noise, rather than the faint, true rPPG signal, leading to poor model generalization. To address this, we propose a new SSL paradigm, Physiological Causal Probing (PCP), which treats the latent rPPG signal as the physical `cause' and the resulting pixel chrominance variations as the `effect'. Its core idea is to shift from passive correlation learning to active, precise intervention: it intervenes on the `effect' based on a hypothesis about the `cause', and verifies whether the post-intervention `effect' changes match physical expectations. We propose the Interv-rPPG framework to implement PCP: an rPPG extractor named PhysMambaFormer hypothesizes the `cause', while a Controllable Physiological Signal Editor conducts precise chrominance-domain interventions on videos based on this hypothesis. Interv-rPPG validates the physical realism of the hypothesis through `Falsifiability via Nulling' and `Axiomatic Equivariance'. Our editor, based on Laplacian pyramid decomposition, performs targeted interventions solely on low-frequency chrominance components, thus preserving non-physiological information while enabling precise rPPG signal editing. Experiments demonstrate that under the strong physical constraints of PCP paradigm, the model successfully escapes the correlation trap, achieving superior in-domain and cross-domain performance on challenging datasets like VIPL-HR, effectively distinguishing between intrinsic low-energy rPPG signals and high-energy noise artifacts.

# Install and compile the prerequisites
- Python 3.9
- PyTorch >= 2.3
- NVIDIA GPU + CUDA
