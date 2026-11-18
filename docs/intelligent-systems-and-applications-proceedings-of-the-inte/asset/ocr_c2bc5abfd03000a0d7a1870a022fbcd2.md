# # Analysis of exercise ventilation with autoregressive model and Hilbert-Huang transform

Hsueh-Ting Chu<sup>1</sup>*, Tich-Cheng Fu<sup>2</sup>

<sup>1</sup>Department of Computer Science and Information Engineering, Asia University, Taichung, Taiwan, htschu@asia.edu.tw
<sup>2</sup>Department of Physical Medicine and Rehabilitation, Chang Gung Memorial Hospital, Keelung, Taiwan, fic6481@gmail.com

**Abstract.** In this study, we propose a method for the quantitative analysis of exercise ventilation signal that is an important diagnostic tool to evaluate the prognosis of chronic heart failure (CHF) patients. An autoregressive (AR) model is used to filter the breath-by-breath measurement of ventilation. Then the signals before reaching the most ventilation are decomposed into intrinsic mode functions (IMF) by Hilbert-Huang transform (HHT). The average amplitude of the second IMF component AmpC2 is used as an indicator about pulmonary function for chronic heart failure patients.

**Keywords:** periodic breathing, ventilation analysis, Hilbert-Huang transform, autoregressive model

# ## 1 Introduction

The rehabilitation of chronic heart failure (CHF) is a slow process and sometimes it is difficult to obtain good progress for a part of patients. Exercise-induced periodic breathing (EPB) was found as an evidence of bad prognosis [1-5]. Therefore, a physiast commonly check exercise breathing patterns of chronic heart failure patients using cardiopulmonary exercise testing (CPET) (Fig.1a) to guide the pharmacological and non-pharmacological treatment for heart failure patients. CPET involves measurements of ventilation (VE) respiratory oxygen uptake (VO2) and carbon dioxide production (VCO2) during a symptom-limited exercise test [6]. On increasing the bicycle workload during a CPET test, both respiratory exchange rate and tidal volume increase at the same time. For more respiratory exchange, there might occur periodic breathing (PB) pattern for some of chronic heart failure patients. Periodic breathing (Fig.1d), found in 1970’s [7], is a phenomenon of abnormal hyperventilation which alternates apneas and hypopneas. In this study, we investigate the difference of ventilation signals between PB and non-PB patients.

From the analysis of cardiopulmonary exercise testing (CPET) measurements, there have been two significant indicators studied in the literature: peak VO2 and