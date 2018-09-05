This wiki gives a simple explanation of parameters and setup of the NEURON model.

## Background
### NEURON simulation basics

   NEURON solves for the longitudinal spread of voltage and current by approximating the cable equation as a series of compartments connected by resistors.

<a href="https://www.codecogs.com/eqnedit.php?latex=c_j&space;\frac{dv_j}{dt}&space;&plus;&space;i_{ion_{j}}&space;=&space;\sum_{k}{\frac{v_k-v_j}{r_{jk}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_j&space;\frac{dv_j}{dt}&space;&plus;&space;i_{ion_{j}}&space;=&space;\sum_{k}{\frac{v_k-v_j}{r_{jk}}}" title="c_j \frac{dv_j}{dt} + i_{ion_{j}} = \sum_{k}{\frac{v_k-v_j}{r_{jk}}}" /></a>

The equation states that the net transmembrane current (left side) is equal to the sum of the axial currents (right side) entering the compartment from all other compartments. The transmembrane voltage, <a href="https://www.codecogs.com/eqnedit.php?latex=v_j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_j" title="v_j" /></a>, and current, <a href="https://www.codecogs.com/eqnedit.php?latex=i_j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?i_{ion_j}" title="i_{ion_j}" /></a>, for each compartment can be specified to evolve as passive ion channels or voltage dependent Hodgkin-Huxely type channels.

***
[NEURON Documentation](https://www.neuron.yale.edu/neuron/static/papers/nc97/nsimenv.pdf)

### Extracellular Fields
<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCable.png" align="middle"/>
<br><br>
<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCircuit.png" align="middle"/>

##### Figure 1.    Default cell in NEURON with extracellular medium connected to ground. **_S. Appukuttan et al. Journal of Neuroscience Methods(2017)_**


In typical neuron simulations, the extracellular medium is considered to be connected to ground. When no extracellular field is present, the membrane potential is calculated as <a href="https://www.codecogs.com/eqnedit.php?latex=v&space;=&space;v_i&space;-&space;v_{extracellular}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v&space;=&space;v_{intracellular}&space;-&space;v_{extracellular}" title="v = v_i - v_{extracellular}" /></a>. Incorporating extracellular fields in NEURON adds a layer between v_extracellular and ground as shown in the figure below. 


<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/Extracellular.png" align="middle"/>


##### Figure 2.    Neuron with extracellular mechanism. **_S. Appukuttan et al. Journal of Neuroscience Methods(2017)_**

The extracellular potential just outside the membrane is termed vext[0] and is controllable by the user. Since it is no longer connected to ground it can influence the membrane potential. A second layer not shown in the figure can be added to model more complex biophysical phenomenon like myelination or nearest-neighbor extracellular interactions. 

***

## Model
### Cell Morphology and Parameters

<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronDendExample.png" width=100% height=75% align="middle"/>

##### Figure 3. Example morphology and applied extracellular potential of 40mV at 300 Hz.

  
<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronSimple1k.png" width=100% height=75% align="middle"/>

##### Figure 4. Simple morphology and applied extracellular potential of 40mV at 1000 Hz.


The cell shape above is specified in the cellN.hoc files. In addition to cell shape, the user can control all parameters of the cell from intercellular resistivity (Ra) to ion conductances (gk_bar, gna_bar, etc). The general classes of parameters and their units are listed below.

<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/Parameters.png"/>

### Defining time varying extracellular potentials
The extracellular potential can be determined for each compartment of the cell for all times. The fields are read in from .txt files and applied in the ecstim_cellN.hoc files.