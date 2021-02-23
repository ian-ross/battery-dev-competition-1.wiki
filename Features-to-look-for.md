Observations:
1.7 partial discharge cycles and a full discharge cycle (where the lower limit 3.6V is reached) followed by 6 partial charge cycles and a full charge cycle (where the upper limit 4.13V is reached)
2.At the first partial charge cycle, a bout of pure charge(no discharge) happens where the current magnitude (22A) is the maximum
3.There are five zones (in the middle 5 cycles) in the 7 partial discharge cycles where the current goes to a negative maximum (-22 to -24A)
4.A unique feature happens at the beginning of discharge only once every 15 sub-drive cycles where the voltage drops from 4.13V to 3.94V. At the beginning of discharge (5.5-6A current is only used). I think this could be the current required to start the bus.
5.Two test cycles will serve as reference cycles to quantify the SOH or remaining capacity.

For a generic algorithm the following points can be considered:
6.Use NMC generic voltage profile to arrive at the starting value for the SOC (V) which in turn corresponds to the remaining capacity. This is going to be a very approximate value.
7.Measure the number of times the current jumps from positive to negative (or) negative to positive in a particular time frame (we can start with a full-cycle which is identified yesterday where the voltage traverses between 4 and 3.7 V and then calculate for a day). These fluctuations are likely to ramp up the degradation compared to a battery that undergoes full charge-discharge cycles.
8.Measure time taken to reach point 2, point 3, and point 4 in the Observations.
9.The impact of deep discharge mentioned in point 4 should be monitored by correlating how many times the current goes into the range -22A to -24A and how it reflects in the time taken to reach from 3.94 from 4.13V (or any other parameter if someone has in mind)
10.Duration of current pulses can be categorized into a few classes say (more than 5s, less than 5 s, and 1s). More the number of short-duration pulses, it is likely to have a higher degradation rate.
