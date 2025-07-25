Use the `jwpure` package to analyze a pure parallel observing scenario. The analysis steps are: setup, instantiate a scenario, specify a constraint, allocate slots, and examine output. 

# Example

We will use the following example to illustrate explanations of the analysis steps:

```python
from jwpure.analyze import Scenario

scenario = Scenario()
slot, config, visit = Scenario.constraint_parameters()
constraint = (slot.inst != 'MIRI') & (visit.nconfig >= 4)
scenario.allocate_slots(constraint)
scenario.summarize(path='demo.txt')
scenario.save('demo.csv')
```

# Setup

## Import the Scenario class

Import the `Scenario` class, which is used to analyze an observing scenario:

```python
from jwpure.analyze import Scenario
```

## Instantiate a Scenario

Instantiate a scenario:

```python
scenario = Scenario()
```

This reads data about past and pending pure parallel slots from the [input file](https://github.com/spacetelescope/jwst-pure-parallel/wiki/Data-Files#input-file) distributed with the package. The slot data are loaded into a `slot` table in a sqlite database in memory.

Each instantiated `scenario` is independent, so you can create multiple scenarios to explore distinct observing scenarios.

## Get parameters used to specify a constraint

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

Slots have properties at the exposure level. For example, `slotdur` is the maximum duration a pure parallel exposure can be without extending beyond the duration of the prime exposure.

Each visit allows one or more pure parallel configurations, so number of configurations (`visit.nconfig`) is a property of a visit. Each pure parallel configuration contains one or more exposure slots, so number of exposure slots (`config.nslot`) is a property of a configuration. The maximum number of pure parallel exposures associated with a prime visit is the sum of `visit.nconfig * config.nslot` over all configurations in the visit.

The number of slots in not always the same for each configuration in a visit. For example, the first pure parallel configuration may corresponds to a short target acquisition confirmation image in the prime visit. The remaining pure parallel configurations may correspond long spectroscopic exposures.


# Specify a Constraint

The [example](#example) above specifies a constraint:

```python
constraint = (slot.inst != 'MIRI') & (visit.nconfig >= 4)
```

In words, this constraint says, "select slots where the prime instrument is not MIRI and the parent visit allows at least four parallel configurations." If you want to use MIRI as the pure parallel instrument, then the MIRI cannot be the prime instrument. If your science requires four MIRI filters, then you want visits that allow at least four parallel configurations.

The slot parameters listed are listed above. 

The following operators are supported for specifying constraints on slot, configuration, and visit parameters:

| Python Operator | Description                  | Example                                      |
|-----------------|------------------------------|----------------------------------------------|
| `==`            | Equal to                     | `slot.inst == 'MIRI'`                        |
| `!=`            | Not equal to                 | `slot.inst != 'MIRI'`                        |
| `>`             | Greater than                 | `slot.slotdur > 300`                         |
| `>=`            | Greater than or equal to     | `slot.slotdur >= 300`                        |
| `<`             | Less than                    | `slot.slotdur < 1000`                        |
| `<=`            | Less than or equal to        | `slot.slotdur <= 1000`                       |
| `.isin([...])`  | Value is in list             | `slot.inst.isin(['MIRI', 'NIRISS'])`         |
| `.between(a,b)` | Value is between a and b     | `slot.slotdur.between(300, 900)`             |
| `~(...)`        | NOT logical condition        | `~(slot.inst == 'MIRI')`                     |
| `&`             | Logical AND                  | `(config.nslot >= 3) & (slot.slotdur >= 300)`|
| `\|`            | Logical OR                   | `(slot.glat <= -30) \|(slot.glat >= 30)`     |

Use parentheses liberally to ensure operators are applied in the order you intend. For example:

```python
(slot.inst != 'MIRI') & (visit.nconfig >= 4)  # explicit evaluation order
```

is more explicit than

```python
slot.inst != 'MIRI' & visit.nconfig >= 4   # depends on operator precedence
```

# Allocate Slots

Allocate slots by applying a constraint:

```python
scenario.allocate_slots(constraint)
```

## Algorithm

The `allocate_slots` method uses the following algorithm to allocate slots that satisfy a user-specified constraint:

1. Find available slots that satisfy user-specified `slot` constraints, ignoring for the moment any user-specified `config` and `visit` constraints. Initially in a scenario, all slots are available. At the end of the first call to `allocate_slots`, some slots are allocated and become unavailable for allocation in subsequent calls for that scenario.

2. Distill the slots just identified in step 1 down to a list of configurations that contain those slots. For each configuration, calculate the number (`config.nslot`) and total duration (`config.configdur`) of slots in each configuration.

3. Find configurations that satisfy user-specified `config` constraints, still ignoring for the moment any user-specified `visit` constraints.

4. Distill the configurations just satisfy 

# Examine Output