# phys7101_2026_resources

**Course materials for the Lancaster University module PHYS7101 "Numerical Methods and Data Analysis": 2026/2027**

Course convenors: Mat Smith (mat.smith@lancaster.ac.uk) and Aneta Stefanovska (aneta@lancaster.ac.uk)

***

This module introduces key techniques in numerical methods and data analysis used across physics and industry. Each week has introductory lectures and a practical session in Python, using real datasets wherever possible.

## Topics

| Week | Topic |
| --- | --- |
| 1 | Introduction; Numerical Computation and Simulation |
| 2 | Root-Finding, Parameter Estimation and Optimisation |
| 3 | Interpolation, Extrapolation, Differentiation and Integration |
| 4 | Error Propagation, Hypothesis Testing and Time-Series Analysis |
| 5 | Uncertainty, Random Processes and Monte Carlo Methods |
| 6 | Numerical Linear Algebra and Clustering |
| 7 | Bayesian Inference, Posterior Distributions and MCMC |
| 8 | Classification and Optimisation |
| 9 | Method Selection |
| 10 | Neural Networks and Scientific Data Analysis |

**Lecture slides** are in [`lectures/`](lectures). The **[glossary](lectures/PHYS7101_glossary.pdf)** explains the terms used in the lectures, with the lecture where each is introduced: a good place to look when a word in a notebook or brief is unfamiliar.

## Assessment

| Component | Coverage | Weight |
| --- | --- | --- |
| Exercise 1 | Weeks 1–3 | 25% |
| Exercise 2 | Weeks 4–6 | 25% |
| Exercise 3 | Weeks 7–10 | 40% |
| In-class assessment | Weeks 6–7 and Week 9 (the better of the two, provided you attend the second) | 10% |

**In-class assessment 1** (Week 6 lab, Monday 9 November): [what to expect, how to prepare, and how it is marked](in_class_assessment/PHYS7101_in_class_assessment1_guide.pdf).

**In-class assessment 2** (Week 9 lab, Monday 30 November), about your plan for Exercise 3: [what to expect, how to prepare, and how it is marked](in_class_assessment/PHYS7101_in_class_assessment2_guide.pdf).

Deadlines and submission links are on Moodle. Exercises 1 and 2 are each submitted as an already-run, annotated Jupyter notebook and a short interpretive statement (max. 300 words). Exercise 3 is an annotated notebook and a 5-page report covering the problem, the methodology, the key results and what they mean. Every submission also needs the mandatory GenAI-usage declaration. See `workshops/week1/week1_setup.ipynb` for details.

## Using these notebooks

Everything runs in [Google Colab](https://colab.research.google.com/): click an **Open in Colab** badge below, then immediately use **File → Save a copy in Drive** so your work is kept. Each notebook loads its data directly from this repository, so nothing needs to be downloaded.

To work locally instead, clone or download the whole repository; the notebooks will then read data from each week's `datasets/` folder.

## Logbook

Keep one logbook for the whole module, starting in Week 1. The recommended format is a Google Doc: **[make your own copy of the template](https://docs.google.com/document/d/1sATUC_XWqk_ZO6NPm3LnXH4TAN1N3lxo4Oj86kBlJVs/copy)**. You're welcome to adapt it to another format; there are also [Word/OneNote](logbook/logbook_template.docx) and [notebook](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/logbook/logbook_template.ipynb) versions. See Section 6 of `week1_setup.ipynb` for what it should contain.

## Python foundations (catch-up, any time)

If the Python in the labs feels like too much at once, this notebook practises the ideas the module uses most, **one at a time**, each with a short exercise and a number to check: arrays, the copy trap, slicing, masks, loops, functions, plots and just enough pandas. Do a section (10–15 minutes) whenever it helps.

| Notebook | Content | |
| --- | --- | --- |
| `python_foundations.ipynb` | Nine short sections, about 25 small exercises with checks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/python_foundations/python_foundations.ipynb) |
| `python_foundations_worked.ipynb` | Worked solutions to the Python foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/python_foundations/python_foundations_worked.ipynb) |

## Week 1 workshop

Work through these in order:

| Notebook | Content | |
| --- | --- | --- |
| `week1_setup.ipynb` | Start here: Colab, notebooks, Markdown, logbooks, submitting work, GenAI | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_setup.ipynb) |
| `week1_tidal_hook.ipynb` | Is this signal or noise? Real Lancaster Quay tidal data; describing data and distributions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_tidal_hook.ipynb) |
| `week1_revision.ipynb` | NumPy, pandas and Matplotlib refresher | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_revision.ipynb) |
| `week1_revision_worked.ipynb` | Worked solutions to the Python refresher | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_revision_worked.ipynb) |
| `week1_foundations.ipynb` | Floating-point error, catastrophic cancellation, algorithmic complexity; take-home exercise | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_foundations.ipynb) |
| `week1_foundations_worked.ipynb` | Worked solutions to the numerical foundations | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_foundations_worked.ipynb) |
| `week1_euler_rk4_lab.ipynb` | Euler vs RK4: which one do you trust? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_euler_rk4_lab.ipynb) |
| `week1_euler_rk4_lab_worked.ipynb` | Worked solutions to Euler vs RK4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week1/week1_euler_rk4_lab_worked.ipynb) |

## Week 2 workshop

Work through the first three in order; keep the fourth as a reference:

| Notebook | Content | |
| --- | --- | --- |
| `week2_python_functions.ipynb` | Start here (15 min): passing functions to functions, `lambda`, `*args`, errors | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_python_functions.ipynb) |
| `week2_python_functions_worked.ipynb` | Worked solutions to the functions toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_python_functions_worked.ipynb) |
| `week2_root_finding.ipynb` | Bisection and Newton–Raphson on Kepler's equation: convergence, breaking Newton, SciPy, orbits from Kepler vs RK4 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_root_finding.ipynb) |
| `week2_root_finding_worked.ipynb` | Worked solutions to root-finding | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_root_finding_worked.ipynb) |
| `week2_fitting.ipynb` | Least squares and χ²: fitting the Lancaster Quay tide, `curve_fit`, χ² scans, judging a fit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_fitting.ipynb) |
| `week2_fitting_worked.ipynb` | Worked solutions to fitting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_fitting_worked.ipynb) |
| `week2_code_and_plots.ipynb` | Reference: writing good code and making good plots. Use it for Exercise 1 and beyond | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_code_and_plots.ipynb) |
| `week2_code_and_plots_worked.ipynb` | Worked solutions to the code-and-plots reference | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week2/week2_code_and_plots_worked.ipynb) |

## Week 3 workshop

Each notebook starts with a short guide to the core sections, what to do first if you are working on Exercise 1, and what to catch up on if you are behind:

| Notebook | Content | |
| --- | --- | --- |
| `week3_interpolation.ipynb` | Filling gaps in the Mauna Loa CO₂ record, Runge's phenomenon, extrapolation and its traps | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week3/week3_interpolation.ipynb) |
| `week3_interpolation_worked.ipynb` | Worked solutions to interpolation | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week3/week3_interpolation_worked.ipynb) |
| `week3_derivatives_integrals.ipynb` | Finite differences and round-off, the CO₂ growth rate, differentiating noisy data, trapezoid and Simpson, the pendulum period | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week3/week3_derivatives_integrals.ipynb) |
| `week3_derivatives_integrals_worked.ipynb` | Worked solutions to derivatives and integrals | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week3/week3_derivatives_integrals_worked.ipynb) |

## Week 4 workshop

Start with the Python toolkit if masks, random numbers, `scipy.stats` or pandas tables are new to you. The main notebook starts with a short guide to its core sections; everything marked *Optional* can wait.

| Notebook | Content | |
| --- | --- | --- |
| `week4_python_toolkit.ipynb` | Start here (15 min): masks and slices, reproducible random numbers, `scipy.stats`, one row per group with pandas; then six optional practice exercises | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_python_toolkit.ipynb) |
| `week4_python_toolkit_worked.ipynb` | Worked solutions to the Week 4 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_python_toolkit_worked.ipynb) |
| `week4_tests_toolkit.ipynb` | Statistical tests in Python (20 min): Welch's t-test and Mann–Whitney, checking assumptions, the size of a difference (bootstrap, Hodges–Lehmann), a results table for many quantities, Pearson and Spearman; then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_tests_toolkit.ipynb) |
| `week4_tests_toolkit_worked.ipynb` | Worked solutions to the statistical tests toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_tests_toolkit_worked.ipynb) |
| `week4_how_sure.ipynb` | How sure are we? Cavendish's density of the Earth, glitches in a time-ordered record, Michelson's speed of light; optional: propagating uncertainty into g by Monte Carlo | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_how_sure.ipynb) |
| `week4_how_sure_worked.ipynb` | Worked solutions to the Week 4 lab | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week4/week4_how_sure_worked.ipynb) |

## Week 5 workshop

Start with the Python toolkit if `rfft`, `spectrogram`, `welch` or `np.roll` are new to you. The main notebook starts with a short guide to its core sections; everything marked *Optional* can wait. Every signal is simulated, so you can check your methods against a known answer before Exercise 2.

| Notebook | Content | |
| --- | --- | --- |
| `week5_python_toolkit.ipynb` | Start here (15 min): spectra with `rfft`, spectra in windows and their average (`spectrogram`, `welch`), uneven times to a regular grid, shifting a signal with `np.roll`, timing code; then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week5/week5_python_toolkit.ipynb) |
| `week5_python_toolkit_worked.ipynb` | Worked solutions to the Week 5 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week5/week5_python_toolkit_worked.ipynb) |
| `week5_rhythms.ipynb` | Rhythms: are successive values independent? Which frequencies, and when (the short-time Fourier transform and averaged spectra); from beat times to a regular series; is a relationship real? (cross-correlation and surrogates); optional: bootstrap for groups, the tide | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week5/week5_rhythms.ipynb) |
| `week5_rhythms_worked.ipynb` | Worked solutions to the Week 5 lab | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week5/week5_rhythms_worked.ipynb) |

## Week 6 workshop

The in-class assessment runs during this lab, so the notebook is designed to work through on your own: a short core, a check after every task, and hints. Start with the Python toolkit if standardising, `PCA`, `KMeans` or `pd.crosstab` are new to you.

| Notebook | Content | |
| --- | --- | --- |
| `week6_python_toolkit.ipynb` | Start here (15 min): standardising, principal components with `np.linalg.svd` and scikit-learn, `KMeans`, comparing clusters with labels; then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week6/week6_python_toolkit.ipynb) |
| `week6_python_toolkit_worked.ipynb` | Worked solutions to the Week 6 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week6/week6_python_toolkit_worked.ipynb) |
| `week6_structure.ipynb` | Structure in many dimensions: why standardise (wine), principal components and the noise floor, k-means checked against the truth: stars, galaxies and quasars from the Sloan Digital Sky Survey | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week6/week6_structure.ipynb) |
| `week6_structure_worked.ipynb` | Worked solutions to the Week 6 lab | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week6/week6_structure_worked.ipynb) |

## Week 7 workshop

Exercise 2 is due this Friday, so this lab is short: the core takes about an hour. Start with the Python toolkit if random numbers, log-probabilities or percentiles are new to you.

| Notebook | Content | |
| --- | --- | --- |
| `week7_python_toolkit.ipynb` | Start here (20 min): reproducible random numbers, why we work with log-probabilities, `-np.inf` for "impossible", percentiles and credible intervals, autocorrelation and the effective number of samples, and the `emcee` sampler checked with ArviZ; then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week7/week7_python_toolkit.ipynb) |
| `week7_python_toolkit_worked.ipynb` | Worked solutions to the Week 7 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week7/week7_python_toolkit_worked.ipynb) |
| `week7_mcmc.ipynb` | Sampling the posterior: write your own Metropolis–Hastings sampler, check it (burn-in, step width, effective sample size), and read off credible intervals for the growth of a sunflower; then make the measurement uncertainty a parameter too. Optional: `emcee` checked with ArviZ (as in Lecture 9), several chains, does the prior matter? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week7/week7_mcmc.ipynb) |

## Week 8 workshop

Exercise 2 is due at 4pm on Thursday 26 November, so spend this lab on it if you need to. Otherwise: the Python toolkit, then the lab notebook (its core takes about 75 minutes). Together they are the data-driven half of Exercise 3, practised on data you know from Week 6.

| Notebook | Content | |
| --- | --- | --- |
| `week8_python_toolkit.ipynb` | Start here (30 min): what machine learning is, in plain words; training and test sets, pipelines with `StandardScaler`, cross-validation and holding out whole groups (`GroupKFold`), decision trees, random forests and nearest neighbours, precision and recall, regression and extrapolation, permutation importance; then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week8/week8_python_toolkit.ipynb) |
| `week8_python_toolkit_worked.ipynb` | Worked solutions to the Week 8 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week8/week8_python_toolkit_worked.ipynb) |
| `week8_learning.ipynb` | Learning from labelled data: classify stars, galaxies and quasars from SDSS colours with a tree, nearest neighbours and a forest; judge them honestly on the real sky, where quasars are rare (precision and recall, holding out regions); predict galaxy redshifts and see what happens beyond the training range. Optional: which features matter? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week8/week8_learning.ipynb) |

## Week 9 workshop

This lab is for Exercise 3, and for the second in-class assessment: a short conversation about your plan for Exercise 3 ([the guide](in_class_assessment/PHYS7101_in_class_assessment2_guide.pdf)). Have your starter notebook open, with its "Your plan" cell filled in. While you wait, or once you've been seen, work on Exercise 3; the optional toolkit below collects pieces you may need.

| Notebook | Content | |
| --- | --- | --- |
| `week9_python_toolkit.ipynb` | Optional (25 min), pieces for Exercise 3 shown on simulated data: least squares with uncertainties and derived quantities; a parameter for extra scatter; an unbinned likelihood for an exponential above a threshold; cyclic features (hour, month); missing values; choosing between models with AIC, BIC and cross-validation (Lecture 12); then optional practice | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week9/week9_python_toolkit.ipynb) |
| `week9_python_toolkit_worked.ipynb` | Worked solutions to the Week 9 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week9/week9_python_toolkit_worked.ipynb) |

## Week 10 workshop

Neural networks in practice, then Exercise 3. The toolkit shows each tool on simulated data; the lab notebook (its core takes about 75 minutes) compares a network with a forest on the SDSS data from Week 8. This is the last lab before the Exercise 3 deadline: bring your questions.

| Notebook | Content | |
| --- | --- | --- |
| `week10_python_toolkit.ipynb` | Start here (30 min): what a neural network is, in plain words, and how it differs from a forest; networks in scikit-learn; scaling the inputs; choosing the size by cross-validation; training and validation loss, and early stopping; random starts; baselines; then optional practice, and the same network in TensorFlow (Keras) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week10/week10_python_toolkit.ipynb) |
| `week10_python_toolkit_worked.ipynb` | Worked solutions to the Week 10 Python toolkit | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week10/week10_python_toolkit_worked.ipynb) |
| `week10_networks.ipynb` | A network against a forest on data you know: galaxy redshifts (baselines, scaling, size, early stopping, random starts), classifying the real sky (precision and recall, holding out regions), what a network does beyond its training data. Optional: is the difference between two methods real? | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/workshops/week10/week10_networks.ipynb) |

## Coursework

| Exercise | Brief and starting notebook | |
| --- | --- | --- |
| Exercise 1: the large-amplitude pendulum (due 4pm, Friday 30 October) | [`coursework/exercise1`](coursework/exercise1) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise1/exercise1_pendulum.ipynb) |
| Exercise 1: exemplar solution, with an example interpretive statement | [`exercise1_pendulum_exemplar.ipynb`](coursework/exercise1/exercise1_pendulum_exemplar.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise1/exercise1_pendulum_exemplar.ipynb) |
| Exercise 1: feedback session slides | [`exercise1_feedback.pdf`](coursework/exercise1/exercise1_feedback.pdf) | |
| Exercise 2: heart and breath (due 4pm, Thursday 26 November) | [`coursework/exercise2`](coursework/exercise2) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise2/exercise2_heart.ipynb) |
| Exercise 2: exemplar solution, with an example interpretive statement | [`exercise2_heart_exemplar.ipynb`](coursework/exercise2/exercise2_heart_exemplar.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise2/exercise2_heart_exemplar.ipynb) |
| Exercise 3: physics and data, two ways (due 12 noon, Monday 11 January). Brief, "How your work is marked", data and report templates | [`coursework/exercise3`](coursework/exercise3) | |
| Exercise 3, Project A: the thermal inertia of the UK (starter notebook) | [`exercise3_A_weather.ipynb`](coursework/exercise3/exercise3_A_weather.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise3/exercise3_A_weather.ipynb) |
| Exercise 3, Project B: earthquakes and explosions (starter notebook) | [`exercise3_B_earthquakes.ipynb`](coursework/exercise3/exercise3_B_earthquakes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatSmithAstro/phys7101_2026_resources/blob/main/coursework/exercise3/exercise3_B_earthquakes.ipynb) |
