# TEAM CELLERATE  - Battery Degradation Mechanics 
# Please challenge and evolve the ideas within.

## Key Performance Indicator

My guess is that remaining battery capacity will be the KPI. If we are given battery data we should know the starting capacity, I believe (hope) this will be the case. If not we will need to create a capacity pseudo-metric of some sort (or maybe there are other things to look at). Either way, we may just need to cumulatively sum the charge that goes into and out of a battery on a daily basis. This will only work if they receive a full charge at least once per day. We need to capture and lock this evaluation first of all, otherwise we will be changing the goal posts of our model. Start by monitoring the charge which never came back I.e. we put in 100 coulombs but only got back 99.98 coulombs. We then know 0.02 coulombs were lost, most likely in irreversible reactions. We can subtract this unit of charge from the original capacity to get a remaining capacity.
  
## Current data

To start with we need to transform current into C-rate, defined as the current through the battery divided by the theoretical current draw under which the battery would deliver its nominal rated capacity in one hour e.g. from 0% to 100 % at 2C would take 0.5 hours, at 0.5C it would take 2 hours. Using this value helps us normalise current to the capacity of the battery (we need to know or infer the capacity of the battery).
We can then create a damage index (lookup table?) which attributed damage to charging C-rate and discharge C-rate through inference from voltage and temperature data. The tables below give you an idea of how C-rate and voltage are related, physically it is related to ion diffusion mechanics in the charge storage medium e.g. when a graphic anode is nearly full the diffusion rate lowers and lithium accumulates and reacts through overpotential on the surface. A similar approach can be taken for temperature, a nominal cell operates between 0 and 20 deg C quite happy, the damage would rise exponentially(ish) as it approaches outer limits -20 and +60 deg C.
Can we establish a sort of ‘damage space’ which is the dimensions of C-rate, voltage and temperature multiplied together. We then sum the amount of time spent daily in each area of the damage space.

## Voltage Data

This is mostly covered by the approach above but there is one unique feature we can see from voltage, the plateaus. This happens when the cell has reached peak voltage (4.2 V usually), at this point the cell is fully charged, but still draws current. But if the cell is fully charged, where is all this extra charge going? My belief is that a significant amount of it is going to irreversible reactions but some may also be lost due to insulator inefficiencies. We can sum the current transfer through each plateau and use it as an additional daily contributor in the damage space.

## Thermal data

There are many forms of battery cooling systems, typically air or liquid cooled are the main differentiator. The temperature data will lag the damage event and should be shifted to account for this. Perhaps by the gradient of the temperature rise dictating how far the shift back should be? This might be useful to ensure the damage is being properly calculated for high current events.

## Resistance data

V=IR, and R increases throughout the battery lifespan. It has the effect of causing a voltage drop as a current is applied, this is due to the equivalent series resistance of the battery. If the ESR grows such that high current draw causes the battery SoC to go below 0% (often at 2.7 V) then the battery will shut down. This is another potential degradation mechanic and will cut off the lower end of the available capacity. We can calculate the ESR by looking for high current pulses and checking the voltage before and after. Ideally the timestep is shorter than the reaction time so we know it is purely electrical and not due to discharge, but this probably won’t be the case.
To conclude this ramble of battery modelling concepts I say that irreversible reactions bring down the top line of our available capacity and resistance will push up the bottom line of our available capacity. Our task is to model and predict the extend to which these lines move based on the events they experience.  
