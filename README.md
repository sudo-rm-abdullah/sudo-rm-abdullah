<div align="center">

<!-- Header Banner -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=1200&color=58A6FF&center=true&vCenter=true&width=700&lines=Abdullah;CS+Student+%26+Data+Science+Intern;ML+%7C+Time-Series+Forecasting+%7C+Computer+Vision;Bioinformatics+%26+Reproducible+Evaluation" alt="Typing SVG" />

<!-- Profile & Social Badges -->
<p>
  <a href="https://github.com/sudo-rm-abdullah">
    <img src="https://img.shields.io/badge/GitHub-sudo--rm--abdullah-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.kaggle.com/abdullahzahid121">
    <img src="https://img.shields.io/badge/Kaggle-abdullahzahid121-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
  <!-- Replace with your LinkedIn URL and email -->
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_HANDLE">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:YOUR_EMAIL">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=sudo-rm-abdullah&label=Profile+Views&color=0e75b6&style=flat-square" alt="Profile Views" />
</p>

</div>

---

Computer Science student at the University of Agriculture, Faisalabad (DCS) and Data Science Intern building reproducible machine learning pipelines across **time-series forecasting**, **computer vision**, **financial fraud detection**, and **computational biology**.

I separate preprocessing from modeling, audit temporal splits for data leakage, benchmark against naive baselines, and report negative results alongside improvements.

---

### Selected Projects

| Project | Approach | Outcome |
| --- | --- | --- |
| **AQI Forecasting & Leakage Audit** | Multi-region evaluation on US EPA (`613,899` cleaned rows, `222` stations), Faisalabad June 2026 (`2,081` hourly rows, `3` stations), and synthetic sensor data (`19,388` rows) using Linear Regression, Prophet, XGBoost, LightGBM, and LSTM | US EPA XGBoost test `RMSE = 6.62` (`R² = 0.8509`); exogenous Prophet reduced demo-station MAE by `70.1%` (`6.43 → 1.92`); LOSO CV Prophet (`R² = 0.722–0.844`) outperformed LSTM (`0.121–0.455`); reproduced and isolated same-timestamp formula leakage (`RMSE = 0.73`). |
| **Human Emotion Detection** | CNN classification pipeline split across preprocessing, training, and evaluation notebooks | Improved validation accuracy from `68.1%` baseline to `78.7%` with class balancing. |
| **Accounting & Financial Fraud Detection** | Stage-separated modeling pipelines on IEEE-CIS and PaySim transaction datasets | Standardized, secret-scrubbed workflows structured for imbalanced tabular benchmarking. |
| **Oxford-IIIT Pet Segmentation** | U-Net semantic segmentation across cleaned TensorFlow and PyTorch training workflows | Reproducible end-to-end mask generation and training pipelines with archived diagnostic runs. |
| **TACO Waste Detection Data Prep** | 5-stage annotation audit, parsing, and dataset preparation pipeline | Refactored monolithic `20.5 MB` notebook into modular preparation stages (~`1.06 MB` clean notebooks). |

**Ongoing & additional work:** RNA-seq differential gene expression analysis on mouse hippocampus (`GRCm39` / `GENCODE v.M30`) using `STAR 2.7.11b`, `samtools v.1.10`, `Psiclass v1.0.3`, `Cufflinks/Cuffdiff v.2.2.1`, and `DESeq2 1.42.1`; `OfficeSight` (YOLO11 person detection); Next.js/React AI agent interface with expandable tool-call execution traces.

### Technical Findings Across Repositories
Across the AQI experiments, monotonic quantile scaling yielded negligible gains for tree-based XGBoost (`RMSE 6.6675 → 6.6562`), residual STL+XGBoost degraded sharply under linear extrapolation (`R² = -348.10`), and irregular hourly timestamps (`51.0%–53.4%` exact 1h gaps) paired with low lag-1 autocorrelation (`~0.36`) capped predictability on synthetic sensor data.

---

### Tech Stack

**Languages & Environments**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

**ML / DL & Computer Vision**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-189AB4?style=flat-square&logo=xgboost&logoColor=white" alt="XGBoost" />
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" alt="LightGBM" />
  <img src="https://img.shields.io/badge/Prophet-0467DF?style=flat-square" alt="Prophet" />
  <img src="https://img.shields.io/badge/YOLO11-00FFFF?style=flat-square&logo=yolo&logoColor=black" alt="YOLO11" />
</p>

**Data & Visualization**
<p>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/statsmodels-2C5282?style=flat-square" alt="statsmodels" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly" />
</p>

---

### GitHub Analytics

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=sudo-rm-abdullah&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sudo-rm-abdullah&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=sudo-rm-abdullah&theme=github-dark-blue&hide_border=true&background=0D1117" alt="GitHub Streak" />
</div>

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=github_dark" alt="Random Dev Quote" />
</div>

---

**Focus areas:** time-series forecasting, leakage auditing and validation rigor, computer vision segmentation/detection, tabular anomaly detection, and bioinformatics pipelines.
