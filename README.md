# GE90-reliability-analysis
  ## Project Overview
  The purpose of this beginners engineering project is to understand turbofan engine reliability and cost analysis using NASA's C-MAPSS simulated engine degradation data file named train_FD001, and G90-90B was studied because its similar thrust output and size as the simulated NASA's C-MAPSS turbojet engine

# Dataset
-Name: NASA C-MAPSS
-Source: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
-Dataset: train_FD001
-Failure Mode: Failure mode: High-pressure compressor degradation
- Method of measurement: Operational cycles

# Method
1. Import and process the dataset using Python Pandas
2. Find the last operational cycle count for each engine before failure.
3. Extract the cycles to failure.
4. Fit a two parameter Weibull and evaluate the shape and scale.
5. Calculate B10 Life, the cycle when 10% of all engine has failed, and calculate the mean time to failure (MTTF).
6. Run maintenance cost optimization to find the best replacement interval and minimum maintenance cost per cycle.
# TOPICs Analyzed
1. Weibull shape (beta)
2. Weibull characteristic life (n)
3. Mean time to Failure (MTTF)
4. B10 life ( total 10% cumulative failure probability)

# Maintenance Cost Optimization
The maintenance cost model was developed to determine the optimum period for preventive replacements based on the fitted Weibull distribution with the following assumptions.
Preventative Maintenance (PM) = $9 Million
Corrective Maintenance (CM) = $30 Million

# Software and Tools
-Python
-Google Colab
-pandas
-Matplotlib
-Reliability Python Lib

#Results
| Reliability Metric | Calculated Value |
|---|---:|
| Shape Parameter (β) | 4.41 |
| Characteristic Life (η) | 225.03 cycles |
| B10 Life | 135.07 cycles |
| Mean Time to Failure (MTTF) | 205.11 cycles |
| 95% Confidence Interval for β | 3.84–5.06 |
| 95% Confidence Interval for η | 214.64–235.92 cycles |

With a Weibull Shape Parameter of 4.41 there is an increasing failure rate which is indicative of progressive degradation and wear-out.

### Weibull Probability Plot
![Weibull Probability Plot](Weibull.png)

Observation: It can be seen the Weibull distribution follows the middle portion of the data very well, but deviates at the lows and highs. This can be primary caused by manufacturing tolerance error causing higher gradual wear.


### Maintenance Cost Optimization
| Optimization Metric | Calculated Value |
|---|---:|
| Preventive Maintenance Cost | $9,000,000 |
| Corrective Maintenance Cost | $30,000,000 |
| Optimal Replacement Interval | 140.95 cycles |
| Minimum Expected Cost per Cycle | $83,537.50 |
### Optimal Replacement Interval
![Optimal Replacement Interval](Optimal_replacement_time_estimation.png)

### Maintenance Cost Sensitivity
![Maintenance Cost Sensitivity](optimal_replacement_interval_CM_cost.png)

Under these assumptions and good as new replacement model, 141 operational cycles is the best time to service the jet engines that yields the lowest cost. When comparing these two results, instead of running the engine to failure strategy, early maintenance reduce the expected cost per cycle by 42.9% shown below.

![Maintenance cost reduction](optimal_replacement_interval_CM_cost.png)



Final Verdict: The Weibull analysis shows an increase in the failure rate due to engine deterioration. Maintenance optimisation shows how statistical reliability models can assist in the area of preventative maintenance and cost reduction. This is based on simulated data and costs and does not reflect actual GE90-90B engine operation.

# Limitations

This project uses simulated engine degradation data rather than actual real GE90-90B records, so thrust ratting do not guarantee similar reliability. All numbers are hypothetical assumptions. Therefore, all results are intended for educational purposes and does not represent actual GE90-90B reliability predictionss.

## References
- [NASA C-MAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)
- [Python Reliability Library](https://reliability.readthedocs.io/en/latest/)




             
