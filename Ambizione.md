# Strategies to model and reduce uncertainty in hydrogeological stochastic modeling

**Notes**

* This research is conducted within the probabilistic paradigm (because of limited data and imperfect models we aim to quantify the uncertainty on model prediction and forecast, [Guillaume et al., 2016](https://doi.org/10.1007/978-3-319-23576-9_28))
* We aim to complete the Swiss army knife of the hydrogeologists with new tools/methods to better account for uncertainties and design strategies to reduce prediction uncertainty.
* The developed tools combined with the existing ones will provide a basis to better understand the modeled systems and to assist water manager in better decision making under uncertainty ([Kundzewicz et al., 2008](https://www.doi.org/10.1623/hysj.53.1.3)).

## A. UNCERTAINTY MODELING
> ‘There are known knowns. There are things we know that we know. There are known unknowns. That is to say, there are things that we now know we don't know. But there are also unknown unknowns. There are things we do not know we don't know.’
>
> -- <cite>Donald Rumsfeld (US Secretary of State for Defence, February 2002, see [Logan, 2009](https://doi.org/10.1093/jxb/erp043))</cite>

The sine qua non condition to quantify model prediction uncertainty is an uncertainty model that accounts for all relevant sources of uncertainty and all information available.
In hydrogeology, many source of uncertainty have been already investigated:

- subsurface heterogeneity
- surface-water groundwater interaction
- recharge
- model initialization ([Maina et al., 2017](https://doi.org/10.1016/j.jhydrol.2017.06.041))
- mode grid size/discretisation 
- data ([Nilsson et al., 2007](https://doi.org/10.5194/hess-11-1551-2007))

However, we identified 3 unexplored areas.

### 1. Impact of Bedrock interpolation uncertainty on groundwater flow model

**Scope:** *Hydrogeology and geology*

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration"> Applied and Environmental Geology Group (University of Basel)

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration"> Geostatistical Algorithms & Image Analysis – Gregoire Mariethoz research group (University of Lausanne)

**Rationale.** When modeling subsurface flow through porous media in valley aquifer, the impervious, lower model boundary of groundwater models is generally set to the bedrock surface. The later is generally interpolated from borehole measurements. Because of data quality issues, data scarcity and complex geological structures, bedrock interpolation at some locations is highly uncertain ([Gomes et al. (2016) Toward improved prediction of the bedrock depth underneath hillslopes: Bayesian inference of the bottom-up control hypothesis using high-resolution topographic data](https://doi.org/10.1002/2015WR018147)). Bedrock topography can have significant impact on subsurface flow because it modifies the groundwater volume and therefore the groundwater flow velocity ([Korus et al., 2016](https://doi.org/10.1111/sed.12314), [Korus, 2018](https://doi.org/10.3390/w10080975)). Few studies that assessed the impact of different bedrock depths on groundwater flow in a *deterministic* framework ([Giacopetti et al., 2016](http://dx.doi.org/10.3390/w8070271), [Foglia et al., 2007](https://doi.org/10.1111/j.1745-6584.2007.00341.x) )

**Research questions:**

* Can we account for uncertainty in borehole data as well as for geological information to quantify the uncertainty on bedrock topography?
* For which geological settings is the uncertainty on bedrock topography the largest?
* When does uncertainty on bedrock topography impact subsurface flow and transport?

**Objectives:** 

* Develop a new uncertainty model of bedrock surface (interpolation) that accounts for 
    - uncertain data
    - complex bedrock topography
    - geological settings, existing data sets
* Quantify the spatial impact of bedrock uncertainty on groundwater forecasts (local vs. global impact).
* Define guidelines when bedrock interpolation matters

**Methods:**

* MPS with training images (training images = bedrock surfaces estimated from other area with dense borehole measurements)
* Geological setting identification to select the best training images
* random forest

Check: [Schweizer et al. (2017) Uncertainty assessment in 3-D geological models
of increasing complexity](doi.org/10.5194/se-8-515-2017)


### 2. Impact of model geometry uncertainty on groundwater flow model predictions

**Scope:** *Hydrogeology*

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  Applied and Environmental Geology Group (University of Basel)

**Rationale.** An adequate size of the model domain is of very high importance for "good" prediction. On the one hand, if the model domain is too small, the uncertain boundary conditions may dominate the model response. On the other hand, if the model domain is very large, models may become "unhandy", and simulations become very expensive with respect to computer memory and CPU ([Farhadian et al., 2016, Optimum model extent for numerical simulation of tunnel inflow in fractured rock](https://doi.org/10.1016/j.tust.2016.07.014)). 


**Research questions:**

* Is there an optimum model extent, a trade-off between model size and boundary condition control?
* Does this optimum depends on 
  * the type of groundwater unit (i.e., groundwater recharge by precipitation or river infiltration).
  * the geological settings (e.g., position of bedrock steps)? 


**Objectives:**

* Quantify the impact of the uncertain model geometry on the model response/forecast depending on the type of groundwater system (recharge by precipitation or river, bedrock steps, etc.)
* Estimate an optimum model extent
* Define guidelines to set groundwater model boundaries at the catchment scale

**Methods:**

 
### 3. Quantify the uncertainty on the boundary conditions

**Scope:** *Hydrogeology*

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  Stanford?

**Rationale.** We focus on specified hydraulic head boundary conditions (Dirichlet boundary condition) and specified flux boundary conditions (Neumann boundary condition). They are often unknown but estimated from hydraulic head measurements and/or hydrological models. Until known, their uncertainty is generally ignored even if the boundary conditions critically control subsurface flow. The quantification of the uncertainty on the boundary conditions is challenging because the boundary condition values can depend on the model settings (hydraulic conductivity, groundwater extraction/infiltration) as well as on the regional hydrogeological conditions (e.g., groundwater heads and flow downstream/upstream, [Maina et al, 2017](http://adsabs.harvard.edu/abs/2017EGUGA..1913877H)). Furthermore, the pumping rate in managed aquifers can strongly influence the aquifer recharge (e.g., surface water infilration) and discharge (i.e., capture of evapotranspiration, groundwater exfiltration, see also "the water budget myth", [Bredehoeft et al., 1982, "The water budget myth"](https://www.nap.edu/read/19530/chapter/7#53), [Bredehoeft, 2005](https://doi.org/10.1111/j.1745-6584.2002.tb02511.x), [Devlin and Sophocleous, 2005](https://doi.org/10.1007/s10040-004-0354-0)) and therefore the boundary condtions. Modelling this coupling is challenging.
When forecasting groundwater flow, the unknown regional hydrogeological conditions must be estimated. This has not be investigated until now.

**Research questions:**

* Can we quantify the uncertainty on the boundary conditions by accounting for the coupling between regional water flux, hydrogeological settings, and pumping rates?
* Is it possible to simultaneously quantify the uncertainty on the boundary conditions as well as on other model parameters (e.g., hydraulic conductivity field)?
* Can we forecast the values of the boundary conditions knowing the weather forecast?

**Objectives:**

1. Develop models of uncertainty on the boundary conditions (models specific to the type of boundary conditions)  that accounts for model specifications and regional hydrogeological conditions.
2. Develop forecast models for boundary conditions


**Methods:**

* Laboratory experiment (**?**) to model groundwater
* Gaussian process
* Machine learning approaches to learn relationship between boundary conditions and hydraulic head/river water stage/precipitation/pumping rate (objective: circumvent the need for additional hydrological models).


### 4. Modeling uncertainty with few representative models

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  David Ginsbourger, Institute of Mathematical Statistics and Actuarial Science, University of Bern

**Scope:** *Probabilistic/stochastic modeling*

**Rationale.** It is often said that models must be built to answer a specific question and that depending on the question, the model will be different. In hydrogeology, it is a common practice to build a multi-purpose groundwater flow model to answer many questions related to the same area. Such multi-purpose groundwater flow models are considered as a tool that is updated when new information is available. In a Bayesian framework not one model but many models are built and run to quantify the uncertainty of a prediction. Handling a large number of models to answer a new question can be challenging and time consuming (for example if it is needed to re-run all the 100'000 models to test a new pumping rate). *Idea* select a small representative set of models, quantify their uncertainty and use them to answer new questions.

* creation of few representative models that well reproduce the model prediction uncertainties
* quantify the uncertainty associated with these representative models
* quantify the introduced bias

Current research focused on specific model response in reservoir production or 2D groundwater flow transport (very smooth response, simple response pattern). **Contribution:** application to complex 3D groundwater flow models

Literature to check: [REF1](https://www.sciencedirect.com/science/article/pii/S0022169415005533), [REF2](https://tminka.github.io/papers/minka-bma-isnt-mc.pdf), [REF3](https://www.tandfonline.com/doi/abs/10.1080/03610926.2017.1348522)


## B. UNCERTAINTY REDUCTION

> Understanding the major sources of uncertainty and whether they are reducible or not will help water authorities to focus efforts toward reducing uncertainty where possible or to develop strategies to cope with the uncertainties if they are irreducible.
>
> -- <cite>[Paton et al., 2013](https://doi.org/10.1002/wrcr.20153)</cite>



Accounting for all possible known sources of uncertainty results in complex models with high-dimensional parameter space and therefore, uncertainty quantification can be a computationally expensive task. This is particularly true for MCMC approaches that are not well adapted to dynamic distributed computing environment even if computer power has strongly increased with cloud computing ([Hayley (2017), The Present State and Future Application of Cloud Computing for Numerical Groundwater Modeling](https://doi.org/10.1111/gwat.12555)). To reduce the computational burden associated with uncertainty quantification, we aim to develop original approaches as shown below.


### 1. Quantifying Bayesian learning potential

**Scope:** *Probabilistic/stochastic modeling*

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  Stanford University

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  David Ginsbourger, Institute of Mathematical Statistics and Actuarial Science, University of Bern

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  Emanuele Borgonovo, Department of Decision Sciences, Bocconi University, Italy

**Rationale.** Context of *prior* exploration ("successful researchers engage in a cycle of theorizing and experimentation so that the results of one experiment become the basis for the hypothesis tested in the next", Good and Hardin, 2012)

**Research questions:**

* how to quantify Bayesian learning potential?
* can we identify parameters that have no Bayesian learning potential and ignore/fix them for uncertainty quantification [Pianosi et al., 2016](https://doi.org/10.1016/j.envsoft.2016.02.008)?
* can we reduce the probability distribution of parameters having a large Bayesian learning potential?
* can we learn where and what to measure to reduce the prediction uncertainty?
* can we determine the degree of model complexity required to answer a specific question (to reduce the computations costs)


**Objectives:**

* Unify recent advances on global sensitivity analysis (e.g., density-based global sensitivity analysis, distance-based global sensitivity analysis) in a Bayesian framework to quantify the *Bayesian learning potential* of model parameters and/or data (which model complexity is necessary? can we learn the model parameters? which data can reduce the prediction uncertainty?).
  * show the link to approximate Bayesian computation (ABC)
  * application of conditional independence to measure asymmetric relationships between variables
  * design distance measures for meaningful clustering of the parameters/data (e.g., 3D raster data, time-series. Distances based on dimensionality reduction)
  * signature based approach: Bayesian learning potential vs. time or vs. event types ([Maina et al., 2017](http://adsabs.harvard.edu/abs/2017EGUGA..1913877H))
  * (better significance measures)
* develop strategy to design future measurements (monitoring network: where and what to measure). Quantify the non-linear relationship between response and data with machine learning.
* reduce parameter uncertainty space by fixing some parameters or shrink prior probability distributions. Quantify the non-linear relationship between response and parameters with machine learning.
* develop a methodology to assess which degree of model complexity is required


**Methods:**

* density-based global sensitivity analysis ([Borgonovo et al., 2016](https://doi.org/10.1111/risa.12555))
* distance-based global sensitivity analysis ([Fenwick et al., 2014](https://doi.org/10.1007/s11004-014-9530-5))
* dimensionality reduction approaches
* machine learning
* distance measures


**Significance.** The proposed approach emphasizes the need for model exploration prior data collection. Model exploration fosters conceptual and alternative thinking in a hypothesis-testing framework, i.e., the 'cycle of theorizing and experimentation so that the results of one experiment become the basis for the hypothesis tested in the next’ ([Good and Hardin, 2012](http://dx.doi.org/10.1002/9781118360125)). 

### 2. Integration of structural information from GPR data

**Scope:** *Hydrogeology, geology*

<img src="https://github.com/emanuelhuber/icons/raw/master/earth_24x24.png" width="12" alt="collaboration" title="collaboration">  Thomas Herrmans

**Rationale.** There are two approaches to condition subsurface models to GPR data:

1. Condition the subsurface models to interpreted GPR data (i.e., to interpreted facies). The interpretation can be manual or automated.
2.  Condition the subsurface models directly to the GPR data, circumventing the interpretation step.

The first approach is the most common. To our knowledge, the second approach has not been yet successfully applied, mainly because

* GPR data can contain complex structural information that can be noisy in terms of pattern
* Subsurface models are idealizations of the subsurface that may not reproduce well the noisy patterns observed on GPR data.
* the distance measures used do not well account for the local structural information content of GPR data.

**Research questions:**

* Is there a distance measure that is well suited to quantify the similarity between GPR data and simulated data from subsurface models?
* Can we account for the noisy patterns observed in GPR data?

**Objectives:**

* develop and test robust distance measures that account for the local structural information (e.g., Wasserstein distance, structure-tensor based distance).
* develop a noise model for geological models (perturbation approach) in a stochastic framework
* test the approach on field GPR data ([check that](http://muri.materials.cmu.edu/?p=186))






## C. OPTIMIZATION UNDER UNCERTAINTY: APPLICATION TO DRINKING WATER SUPPLY SYSTEMS

> [Water safety is the] Water supply that protects water availability and human health with a high degree of practical certainty" 
>
> <cite>TECHNEAU, 2009_Hokstad-et-al_methods-for-risk-analysis-drinking-water-systems.pdf </cite>

*Scope: hydrogeology, water supply*

* Online monitoring: combine model + measurements to extract patterns/signatures for risk assessment
* Stress test for water supply... 
* account for resilience of the system (=the ability of a dynamc multispecies ecological system to
persist with the same basic structure when subjected to
stress)

### 1. Groundwater monitoring frequency and location

**Rationale.** In Switzerland, groundwater is often probed about twice a years for chemical and biological analyzes. In 2017, a freon contamination was early detected thanks to such routine controls. But what would have happened if the control would have taken place 6 months later?

**Research questions:**

- How often should the groundwater be sampled for chemical and biological analyzes to early detect contamination (allowing for mitigating measures to be taken)? 
- Where should be groundwater sampled?

### 2. early detection of groundwater contamination through online monitoring of key parameters

* Using past history + modeling > define anomalous situation
* Online pattern learning

### 3. Groundwater protection zone

Account for:

* use conflicts
* max necessary groundwater withdrawal (defines max extent protection zone)
* financial compensation (is really uncertain and case dependent) for use restriction of the property
* financial loss because groundwater protection zone stop the city expansion 


### 4. Stress tests for water supply network

**Research questions**:

* which degree of infrastructure redundancy given residual risk is required to ensure water supply?

**Objectives:**

* Risk simulation: contamination, droughts, floods
* Model the impact of contamination, droughts, floods on the water supply network: how much water can be still supplied?
* Quantify the degree of redundancy of the infrastructure as a function of the *accepted residual risk*


distinguish between risk probability and impact.
  * Micro-pollution: high probability (discharge waste water treatment plant) but low impact
  * Freon contamination: very low probability but large impact



