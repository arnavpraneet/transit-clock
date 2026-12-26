# Transit Clock

How accurately can we predict the midpoint of a TrES-3b transit if we estimate its orbital period from observations 3, 274 or 581 orbits apart?

## Prediction

For a planet with a constant period, a linear transit ephemeris predicts the midpoint of transit number $E$:

$$T(E) = T_0 + E P$$

Here $T_0$ is the reference transit midpoint, $E$ counts completed orbits since that transit, and $P$ is the orbital period in days.

For two observations separated by $N$ orbits, estimate the period as $(T_N - T_0)/N$. If the measured interval is off by 60 seconds, the period estimate is off by 20 seconds over three orbits but only about 0.10 seconds over 581. With comparable timing uncertainties and correct orbit counts, we expect the longer baseline to give more accurate forecasts on average.

## Experiment

Use the 12 published TrES-3b transit midpoints from [Table 7, page 13](https://arxiv.org/pdf/1704.03697#page=13). This is a retrospective test using a known planet.

| Method | Epochs used to estimate the schedule |
| --- | --- |
| Short baseline | 0, 3 |
| Intermediate baseline | 0, 274 |
| Long baseline | 0, 581 |
| Straight-line fit | 0, 3, 274, 310, 568, 581 |

For the straight-line fit, estimate both the reference time and the period. Evaluate every schedule at epochs 810, 859, 865, 875, 888 and 901.

Subtract each predicted time from the observed time and multiply by 1,440 to convert days to minutes. A positive residual means the transit occurred later than predicted. Compare methods using the mean of the six absolute residuals.

## Interpretation

A small error in the estimated period accumulates with each orbit, even if the true period stays constant. A single timing discrepancy cannot establish orbital decay.

The longer baselines also end closer to the test observations. The comparison measures how well each schedule predicts these six transits, leaving the separate effects of baseline length and forecast distance unresolved.
