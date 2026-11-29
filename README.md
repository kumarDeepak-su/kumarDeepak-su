<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Deepak Kumar: seismic imaging, inversion and research software">
</p>

<p align="center">
  <b>Assistant Professor · Department of Seismic Research<br>
  <a href="https://www.igf.edu.pl/en/science/departments/department-of-seismic-research/staff-seismic-research/deepak-kumar/">Institute of Geophysics, Polish Academy of Sciences</a> · Warsaw, Poland</b>
</p>

<p align="center">
  <a href="https://deepgeoscientist.pages.dev"><img src="https://img.shields.io/badge/Portfolio-0B3035?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://orcid.org/0000-0001-7677-860X"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://www.researchgate.net/profile/Deepak-Kumar-74"><img src="https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate"></a>
  <a href="https://www.linkedin.com/in/deepak-kumar-geoscientist/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:deepak.kumar@igf.edu.pl"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge" alt="Email"></a>
</p>

---

### About

I image the Earth's interior with seismic waves, and build the computational methods that make those images trustworthy.

My work sits between classical geophysics and machine learning: wide-angle and 3-component seismic imaging of the crust and upper mantle, travel-time tomography, full-waveform and impedance inversion, and deep learning that is constrained by physics rather than replacing it. A recurring theme in my research is **calibrated uncertainty**: an inversion result is only useful if you know how much to trust it.

- Lithospheric-scale seismic imaging, crust–mantle structure and seismic anisotropy
- Full-waveform inversion, velocity model building, tomography
- Physics-informed deep learning for inverse problems
- Open-source research software for seismic processing and imaging
- High-performance computing for 3-D seismic modeling and inversion
- CCUS: seismic characterization and monitoring for CO<sub>2</sub> storage

**Currently**

- Building a 3-D velocity model of the north-western Svalbard continental margin from about 50,000 wide-angle travel-time picks on eight profiles (SW3D ray tracing and inversion on the Ares supercomputer).
- Developing [SeisDesk](https://github.com/kumarDeepak-su/seisdesk), an open-source desktop application for seismic processing, imaging and inversion.
- Principal investigator of three PLGrid computing grants: GPU deep-learning inversion on Athena and CPU ray tracing on Ares.

Before IGF PAS, I led velocity model building and depth imaging work at IndiCOMET Geoscience, consulted on 3-D seismic interpretation for Planetone Group in Dubai, and worked on seismic processing, inversion and CCUS studies at CSIR-NGRI (India), where my PhD produced crustal velocity and anisotropy models of the Archean Dharwar Craton from 3-C wide-angle seismic data.

---

### SeisDesk

**[SeisDesk](https://github.com/kumarDeepak-su/seisdesk)** is an open-source (GPL-3.0) desktop application for seismic data processing, reflection imaging and arrival-time inversion, written in Python with NumPy, SciPy and Qt (PySide6).

- Reads SEG-Y, SU and SEG-2 data, with SPS survey geometry
- Interactive multi-phase picking, velocity analysis, NMO/DMO and statics
- Time and depth migration (Kirchhoff, phase-shift and wave-equation methods), refraction tomography and seismic modeling
- Saved, repeatable processing flows that run in the GUI or in batch
- Windows installers (CPU and CUDA editions) with a user manual; both editions pass 399 automated tests

<p align="center">
  <img src="https://raw.githubusercontent.com/kumarDeepak-su/seisdesk/a57aace596fdf218ae3ede8f1ff2882a5c4fe486/seisdesk/docs/images/m18_velocity_analysis.png" width="58%" alt="SeisDesk velocity analysis: semblance panel with picks, CMP gather and NMO-corrected gather">
  <img src="https://raw.githubusercontent.com/kumarDeepak-su/seisdesk/a57aace596fdf218ae3ede8f1ff2882a5c4fe486/seisdesk/docs/images/m21_stack_time_migration.png" width="39%" alt="CMP stack, phase-shift time migration and Kirchhoff prestack time migration of an example marine line">
</p>

<p align="center">
  <a href="https://github.com/kumarDeepak-su/seisdesk/releases/latest"><b>Download SeisDesk (Windows installers)</b></a> ·
  software paper submitted to <i>SoftwareX</i> · migration tutorial submitted to <i>Geohorizons</i>
</p>

---

### Research code

| Repository | What it does | Paper |
|---|---|---|
| **[DEEP_FWI_GIPE](https://github.com/kumarDeepak-su/DEEP_FWI_GIPE)** | Deep residual full-waveform inversion on a geometry-invariant physics encoding. A six-member ensemble corrects a classical ADMM-FWI prior, conformal prediction calibrates its intervals, and a held-out-shot physics audit rescales them on unseen acquisition geometries without ground truth. Runs on a laptop. | *Computers & Geosciences*, under review · [arXiv:2607.28535](https://arxiv.org/abs/2607.28535) |
| **[Physics-Informed-Neural-Network](https://github.com/kumarDeepak-su/Physics-Informed-Neural-Network)** | ADMM-guided physics-informed deep learning for 2-D acoustic impedance inversion with reweighted ℓ<sub>1</sub> sparse regularization, including complete Marmousi-2 and field-data runs with the records of every reported experiment. | *IEEE TGRS*, revised version under review · [EarthArXiv](https://doi.org/10.31223/X56J49) |
| **[Seismic processing notebooks](https://github.com/kumarDeepak-su/Seismic_Processing_Inversion_Modelling_WaveSImmulation)** | Python notebooks for seismic recordings (.mcs, or SEG-Y through ObsPy): filtering and cleaning, spectral and polarization analysis, STA/LTA event detection, interactive P/S phase picking and damped least-squares travel-time inversion. | — |
| **[Milestone_Project_AIML](https://github.com/kumarDeepak-su/Milestone_Project_AIML)** | Projects from my online AI/ML program with UT Austin: computer vision, NLP, neural networks, ensemble, supervised and unsupervised learning, and recommender systems. | — |

---

### Publications

**Journal articles**

- **Kumar, D.** and Behera, L. (2024). Inversion of 3-C seismic data to delineate P- and S-wave velocity structure, composition and anisotropy model of the Dharwar Craton, southern India. *Geohorizons*, 29(1).
- **Kumar, D.** and Behera, L. (2023). Upper-crustal structure, compositions and tectonic settings obtained from Perur–Chikmagalur 3-C seismic profile of Archean Dharwar Province, southern India. *Acta Geophysica*, 72(4), 2521–2553. [doi:10.1007/s11600-023-01226-x](https://doi.org/10.1007/s11600-023-01226-x)
- Behera, L. and **Kumar, D.** (2022). Deep crustal structure and compositions for tectonic and geodynamic implications of the Dharwar Craton (Southern India) inferred from 3-C wide-angle seismic data. *Journal of Asian Earth Sciences*, 227, 105092. [doi:10.1016/j.jseaes.2022.105092](https://doi.org/10.1016/j.jseaes.2022.105092)

**Under review and submitted**

- **Kumar, D.**, Tripathi, J. N. and Behera, L. Reliability-calibrated deep residual full-waveform inversion using geometry-invariant physics encoding: synthetic validation and zero-shot Marmousi-2 testing. *Computers & Geosciences*, under review. [arXiv:2607.28535](https://arxiv.org/abs/2607.28535)
- **Kumar, D.** and Tripathi, J. N. ADMM-guided physics-informed deep learning for two-dimensional acoustic impedance inversion with reweighted ℓ<sub>1</sub> sparse regularization. *IEEE Transactions on Geoscience and Remote Sensing*, revised version under review. [EarthArXiv doi:10.31223/X56J49](https://doi.org/10.31223/X56J49)
- **Kumar, D.**, Behera, L., Czuba, W. and Środa, P. Calibrated uncertainty for wide-angle crustal models: how firmly is the Dharwar Craton Moho actually constrained? *Geophysical Journal International*, under review. [arXiv:2607.28199](https://arxiv.org/abs/2607.28199)
- **Kumar, D.** and Behera, L. Evidence of Hales-discontinuity and anisotropy characterization towards Central and Western Dharwar Craton, Southern India. *Tectonophysics*, under review.
- **Kumar, D.**, Czuba, W., Janik, T. and Środa, P. Crustal and lithospheric structure of the Spitsbergen continental margin and Archean cratons: a comparative review of seismic structure and geodynamic evolution. Submitted to *Tectonophysics*.
- **Kumar, D.** SeisDesk for seismic data processing, imaging and inversion. Submitted to *SoftwareX*.
- **Kumar, D.** Prestack time and depth migration with SeisDesk. Tutorial submitted to *Geohorizons*.
- **Kumar, D.**, Pandit, V. and Ojha, R. Discrimination transfers but thresholds do not: external validation of convolutional and transformer pneumonia classifiers on adult and paediatric chest radiographs. *Signal, Image and Video Processing*, under review. [Research Square preprint](https://doi.org/10.21203/rs.3.rs-11686682/v1)

---

### Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Slurm](https://img.shields.io/badge/Slurm-2E4053?style=flat-square)

| Area | Software |
|---|---|
| Processing | ProMAX · FOCUS (Echoes) · Seismic Unix · SeisDesk |
| Imaging, inversion and modeling | Rayinvr · SW3D · Deepwave |
| Interpretation | Petrel · DecisionSpace Geosciences (Landmark) · OpendTect |
| High-performance computing | Slurm on GPU (Athena) and CPU (Ares) clusters, PLGrid |

---

<p align="center">
  <i>Open to collaboration on seismic imaging, inverse problems, uncertainty quantification and CCUS monitoring.</i>
</p>
