These are a few examples on how to use the jwpure package to analyze a pure parallel observing scenarios

# NIRISS WFSS

In this example, we define a scenario for a Pure Parallel program using NIRISS/WFSS as parallel instrument [inst]. Our goal is to include at least four configurations [nconfig] : two for direct imaging and two for spectroscopy using one of the grisms. If visits with six configurations are available, both grisms will be included. The exposure time [configdur] should range between 600 seconds (for the direct imaging)  and up to 2000 seconds (for the grism observations). In each configuration we would like to have at least 3 dither positions [nslots]. Additionally, we restrict the sky position to regions with an absolute galactic latitude [glat] greater than 30 degrees.

The following script checks how many visits in previous cycles included at least six configurations that match our requirements. It also determines, from the remaining pool, how many visits included at least four matching configurations.


```python
from jwpure.analyze import Scenario

slot, config, visit = Scenario.constraint_parameters()
scenario = Scenario()

for nconfig in [6,4]:           # search for visits with 6 configuration first, then 4
    constraint = (
 
       (slot.inst != 'NIRISS') &             # filter all the parallel slots available to NIRISS
       (~slot.glat.between(-30,30)) &        # filter on the position on the sky 
       (config.nslot >= 3) &                 # at least 3 slots (dithers) in each configuration
       (config.configdur.between(600,3000)) & # the minimum and maximum total amount of time (seconds) in each configuration
       (visit.nconfig >= nconfig)
    )
    scenario.allocate_slots(constraint)

scenario.summarize('summary_example_1.txt') # save the summary table 
scenario.save('scenario_example_1.csv')     # save the scenario with all the details

```

Output : 
```
cycle pure_subset nslot nconfig nvisit hours
----- ----------- ----- ------- ------ -----
    1           0 21157    5865   2052  2565
    1           1   891     195     25    60 pure_subset = 1   has 6 configurations    
    1           2   364      81     20    32 pure_subset = 2   has 4 configurations
    2           0 16509    4550   1740  1917
    2           1   339      87      8    26
    2           2   420     104     26    40
    3           0 15262    3573   1557  2297
    3           1    84      21      3     6
    3           2   112      26      6     8
    4           0 24487    6253   2378  3396
    4           1    96      14      2     5
    4           2    80      20      5     7
```

# MIRI IMAGING
 
In this example, we define a scenario for a Pure Parallel program using MIRI/IMA as the parallel instrument (_slot.inst_). The objective is to include at least three different filters per visit (visit.nconfig), with each configuration comprising a minimum of six dither positions (_config.nslot_). To reduce the impact of cosmic rays, we constrain the duration of each slot (_slot.slotdur_) to be between 150 and 500 seconds.

```python
from jwpure.analyze import Scenario
slot, config, visit = Scenario.constraint_parameters()
scenario = Scenario()

constraint = ( 
       (slot.inst != 'MIRI') &
       (slot.slotdur.between(150,500) ) &        
       (config.nslot >= 6) &               
       (visit.nconfig >= 3)
    )
scenario.allocate_slots(constraint)

scenario.summarize('summary_example_2.txt')
scenario.save('scenario_example_2.csv')
```

Output : 
```
cycle pure_subset nslot nconfig nvisit hours
----- ----------- ----- ------- ------ -----
    1           0 22103    6107   2078  2638
    1           1   309      34     10    18
    2           0 17060    4714   1766  1972
    2           1   208      27      6    12
    3           0 14818    3554   1541  2272
    3           1   640      66     21    39
    4           0 24383    6253   2378  3386
    4           1   280      34      6    22
```