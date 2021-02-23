Concept Snapshot from Slack, needs clarification and detail

I think we should make our own quasi-capacity value which we fit/train against. Use coulomb counting as the system goes up and down to between 4.2 and 3.6 V. This will give us a more frequent trend to follow which should be reflective of the actual capacity trend.

So, what do you think of Richard's "quasi-capacity" coulomb counting idea? I don't quite understand it, but presumably the idea is to start from a fully charged state (about 4.1V, but we can just identify local maxima, I guess) and integrate the current (over what period? until the first time the voltage falls to 3.6V?). Then assign that integral to some time point in the middle of the integration period to make a "quasi-capacity" time series?

You also need to measure the quantity of charge that was input on the charge cycle (from 3.6 V to 4.1 V). Building upon what Simon said we can actually do this between any (and all?) voltage windows e.g. 3.7 to 3.9 V etc. Perhaps by combining this with prominent features (high charge/discharge rates, temperature, state-of-charge)  we can get a better idea of how those features affected the capacity in that window...

Yes. You can get a single value from a charge/discharge cycle by subtracting the discharge capacity from the charge capacity. That gives you the capacity loss due to irreversible reactions.

Can you think of that difference as measuring a drop in the coulombic efficiency of the cell then? Is that the right way to think about it? (Or a reasonable way to think about it?)

I think the ratio of the charge to discharge will give the columbic efficiency of the 'cycle'. But a problem here is that they are not symmetrical, the current for charge and discharge is not the same (so the ratio is skewed). Perhaps we can use that to our advantage though and find a symmetrical (or as close to) baseline charge/discharge feature, derive the coulombic efficiency, then see how other asymmetrical features (even those at different timescales) deviate.