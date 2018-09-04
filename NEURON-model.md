This wiki gives simple explanation of parameters and setup of the NEURON model.

### NEURON mathematics in a nutshell

NEURON solves for the longitudinal spread of voltage and current by approximating the cable equation as a series of compartments connected by resistors.

<a href="https://www.codecogs.com/eqnedit.php?latex=c_j&space;\frac{dv_j}{dt}&space;&plus;&space;i_{ion_{j}}&space;=&space;\sum_{k}{\frac{v_k-v_j}{r_{jk}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?c_j&space;\frac{dv_j}{dt}&space;&plus;&space;i_{ion_{j}}&space;=&space;\sum_{k}{\frac{v_k-v_j}{r_{jk}}}" title="c_j \frac{dv_j}{dt} + i_{ion_{j}} = \sum_{k}{\frac{v_k-v_j}{r_{jk}}}" /></a>

The equation states that the net transmembrane current (left side) is equal to the sum of the axial currents entering the compartment from all other compartments. The transmembrane voltage, <a href="https://www.codecogs.com/eqnedit.php?latex=v_j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?v_j" title="v_j" /></a>, and current, <a href="https://www.codecogs.com/eqnedit.php?latex=i_j" target="_blank"><img src="https://latex.codecogs.com/gif.latex?i_{ion_j}" title="i_{ion_j}" /></a>, can be specified by passive ion channels or voltage dependent Hodgkin-Huxely type channels.

### Extracellular Fields
<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCable.png" align="middle"/>



<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCircuit.png" align="middle"/>


##### Figure 1.    Single cell in NEURON. **_S. Appukuttan et al. Journal of Neuroscience Methods(2017)_**

All points outside the membrane are typically considered to be connected to ground. When no extracellular field is present the membrane potential is calculated as v-v_i -v_e. Incorporating extracellular fields in NEURON adds a layer between v_extracellular and ground as shown in the figure below. 


<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/Extracellular.png" align="middle"/>


##### Figure 2.    Neuron with extracellular mechanism. **_S. Appukuttan et al. Journal of Neuroscience Methods(2017)_**

The extracellular potential just outside the membrane is termed vext[0] and is controllable by the user. Since it is no longer connected to ground it can influence the membrane potential. A second layer not shown in the figure can be added to model more complex biophysical phenomenon like myelination nearest-neighbor extracellular interactions. 