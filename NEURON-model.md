This wiki gives simple explanation of parameters and setup of the NEURON model.

### NEURON mathematics in a nutshell

NEURON solves for the longitudinal spread of voltage and current by approximating the cable equation as a series of compartments connected by resistors.

(1)    <img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/DiscreteCableEq.png"/>

The equation states that the net transmembrane current (left side) is equal to the sum of the axial currents entering the compartment from all other compartments j not equal to k. The transmembrane voltage and current $v_j$ and $i_j$ can be specified by passive ion channels or voltage dependent hodgkin-huxely equations.

### Extracellular Fields
<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCable.png" align="middle"/>



<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/NeuronModelCircuit.png" align="middle"/>

##### Figure 1. 
Single cell in NEURON. _S. Appukuttan et al. Journal of Neuroscience Methods(2017)_

All points outside the membrane are typically considered to be connected to ground. When no extracellular field is present the membrane potential is calculated as v-v_i -v_e. Incorporating extracellular fields in NEURON adds a layer between v_exgracellular and ground as shown in the figure below. 


<img src="https://github.com/tomriis/TemporalInterference/blob/cell_models/figures/Extracellular.png" align="middle"/>


##### Figure 2.
Neuron with extracellular mechanism. _S. Appukuttan et al. Journal of Neuroscience Methods(2017)_

The extracellular potential just outside the membrane is termed vext[0] and is controllable by the user. Since it is no longer siconnected to ground it can influence the membrane potential (v). A second layer not shown in the figure can be added to model more complex biophysical phenomenon like myelination nearest-neighbor extracellular interactions. 
