Use the `jwpure` package to analyze a pure parallel observing scenario. The analysis steps are: setup, instantiate a scenario, specify a constraint, allocate slots, and examine output. 

We will use the following example to illustrate explanations of the analysis steps:

```python
from jwpure.analyze import Scenario

slot, config, visit = Scenario.constraint_parameters()
scenario = Scenario()
constraint = (slot.inst != 'MIRI') & (visit.nconfig >= 4)
scenario.allocate_slots(constraint)
scenario.summarize(path='demo.txt')
scenario.save('demo.csv')
```

# Setup

Import the `Scenario` class, which is used to analyze an observing scenario:

```python
from jwpure.analyze import Scenario
```

Use the `constraint_parameters` static method to get three objects that contain parameters used to constrain pure parallel exposure slots, pure parallel configurations, and prime visits:

```python
slot, config, visit = Scenario.constraint_parameters()
```

Print each container to get a brief summary of the parameters used to constrain parallel slots, parallel configurations, and prime visits:

```
>>> print(slot)
slot.inst - Prime instrument (MIRI, NIRCam, NIRISS, NIRSpec)
slot.slotdur - Duration [s] of the parallel slot
slot.ra - Right ascension [deg] of the prime visit
slot.dec - Declination [deg] of the prime visit
slot.elat - Ecliptic latitude [deg] of the prime visit
slot.glat - Galactic latitude [deg] of the prime visit

>>> print(config)
config.nslot - Number of parallel exposure slots in configuration
config.configdur - Total slot duration [s] in configuration

>>> print(visit)
visit.nconfig - Total number of parallel configurations in vist
```

# Instantiate a Scenario

Instantiate a scenario:

```python
scenario = Scenario()
```

This reads pure parallel slot data from the [input file](https://github.com/spacetelescope/jwst-pure-parallel/wiki/Data-Files#input-file) distributed with the package and constructs a database in memory.



# Specify a Constraint

The following syntax options are supported for specifying constraints using the domain-specific language (DSL):


| Python Operator | Description                  | Example                             |
|-----------------|------------------------------|------------------------------------------|
| `==`            | Equal to                     | `Slot.inst == 'MIRI'`                    |
| `!=`            | Not equal to                 | `Slot.inst != 'MIRI'`                    |
| `>`             | Greater than                 | `Slot.slotdur > 300`                     |
| `>=`            | Greater than or equal to     | `Slot.slotdur >= 300`                    |
| `<`             | Less than                    | `Slot.slotdur < 1000`                    |
| `<=`            | Less than or equal to        | `Slot.slotdur <= 1000`                   |
| `.isin([...])`  | Value is in list             | `Slot.inst.isin(['MIRI', 'NIRISS'])`     |
| `.between(a,b)` | Value is between a and b     | `Slot.slotdur.between(300, 900)`         |
| `~(...)`        | NOT logical condition        | `~(Slot.inst == 'MIRI')`                 |
| `&`             | Logical AND                  | `(config.nslot >= 3) & (Slot.slotdur >= 300)`|
| `\|`            | Logical OR                  | `(Slot.glat <= -30) \|(Slot.glat >= 30)` |



# Allocate Slots

# Examine Output