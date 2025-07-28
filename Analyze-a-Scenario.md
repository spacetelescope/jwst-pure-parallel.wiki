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

## Get constraint parameters

Use the `constraint_parameters` static method to get three objects that contain parameters used to constrain pure parallel exposure slots, pure parallel configurations, and prime visits:

```python
slot, config, visit = Scenario.constraint_parameters()
```

Print each container to get a brief summary of the parameters used to constrain parallel slots, prime configurations, and prime visits:

```
>>> print(slot)
slot.inst - Prime instrument (MIRI, NIRCam, NIRISS, NIRSpec)
slot.slotdur - Duration [s] of the parallel slot
slot.ra - Right ascension [deg] of the prime visit
slot.dec - Declination [deg] of the prime visit
slot.elat - Ecliptic latitude [deg] of the prime visit
slot.glat - Galactic latitude [deg] of the prime visit

>>> print(config)
config.nslot - Number of parallel exposure slots in prime configuration
config.configdur - Total slot duration [s] in prime configuration

>>> print(visit)
visit.nconfig - Total number of parallel configurations in prime visit
```

Slots have properties at the exposure level. For example, `slot.slotdur` is the maximum duration a pure parallel exposure can be without extending beyond the duration of the prime exposure. In APT, `slot.slotdur` is the same for all slots in a configuration, except that the first slot is longer by 31 seconds when NIRCam is the prime instrument or 10-20 seconds when MIRI is the prime instrument. If you constrain the maximum value of `slot.slotdur` (e.g., to leave long duration slots for other users, thanks!), check whether you inadvertently excluded the first slot in any NIRCam or MIRI configurations. Observatory pointing (`slot.ra`, `slot.dec`, `slot.elat`, `slot.glat`) is a slot property because usually each slot in a configuration is a different pointing offset in a dither pattern.

Configurations have properties at the prime instrument configuration level. Each prime configuration is a single procedure call (`activity`) in the observation specification (`visit file`). Each prime activity specifies optical configuration of the prime instrument, detector configuration for the prime instrument, and dither offsets for the observatory. By design, the parallel instrument can have only one configuration for all slots (exposures) in a prime configuration. Configuration properties are number of parallel slots (`config.nslot`) and total duration of parallel slots (`config.configdur`) in each configuration.

Visits have properties at the prime visit level. Each prime visit has one or more prime configurations, so number of configurations (`visit.nconfig`) is a property of a visit. The number of slots in not always the same for each configuration in a visit. For example, the first prime configuration with parallel slots may be a short target acquisition confirmation image and the remaining prime configurations with parallel slots may be long dithered spectroscopic exposures. The maximum number of pure parallel exposures associated with a prime visit is the sum of `visit.nconfig * config.nslot` over all prime configurations in the visit. 

# Specify a Constraint

The [example](#example) above specifies a simple constraint:

```python
constraint = (slot.inst != 'MIRI') & (visit.nconfig >= 4)
```

In words, this constraint says, "select slots where the prime instrument is not MIRI and the prime visit has at least four configurations with parallel slots." If you want to use MIRI as the pure parallel instrument, then the prime instrument cannot be MIRI. If your science requires four MIRI filters, then you want prime visits with at least four prime configurations with parallel slots.

Constrain slot, configuration, and visit parameters (described [above](#get-constraint-parameters)) using these operators:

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

Use parentheses liberally to ensure operators are evaluated in the order you intend. For example:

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

1. Find available slots that satisfy user-specified `slot` constraints, ignoring for the moment any user-specified `config` and `visit` constraints. Initially in a scenario, all slots are available. At the end of the first and subsequent calls to `allocate_slots`, some slots are allocated and become unavailable for allocation in subsequent `allocate_slots` calls.

2. Distill the slots just identified in step 1 down to a list of configurations that contain those slots. For each configuration, calculate the number (`config.nslot`) and total duration (`config.configdur`) of slots in each configuration.

3. Find configurations that satisfy user-specified `config` constraints, still ignoring for the moment any user-specified `visit` constraints.

4. Distill the configurations just identified in step 3 down to a list of visits that contain those configurations. For each visit, calculate the number (`visit.nconfig`) of configurations in each visit.

5. Apply the full user-specified constraint to the list of available slots, the distilled list of configurations with compliant slots, and the distilled list of compliant configurations. Allocate the resulting set of compliant slots by setting the value of `pure_subset` to `1` for the first call to `allocate_slots`, 2 to the second call, etc.

## Repetition

You can call `allocate_slots` multiple times in a single instantiated `scenario`. The first call allocates slots that satisfy your first constraint. The second call allocates any remaining slots that satisfy your second constraint. Repeat as desired. This capability allows you to explore an observing scenario where you use different subsets of slots for different purposes. For example, the first subset could be slots in prime visits that are perfect for your science (e.g., `visit.nconfig > 6`) and the second subset could be slots in prime visits that are still very valuable scientifically (e.g., `visit.nconfig > 4`). In a [summary table](https://github.com/spacetelescope/jwst-pure-parallel/wiki/Data-Files#summary-table), the value of `pure_subset` (i.e., 1, 2, 3, ...) indicates which call to `allocate slots` allocated the slots. A value of `0` corresponds to slots that were never allocated. See this [example](https://github.com/spacetelescope/jwst-pure-parallel/wiki/Examples#niriss-wfss).

# Examine Output

The [example](#example) creates two output files:

```python
scenario.summarize(path='demo.txt')
scenario.save('demo.csv')
```

These types of output files are described [here](https://github.com/spacetelescope/jwst-pure-parallel/wiki/Data-Files#output-files).