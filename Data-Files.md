# Output Files

After instantiating an observing scenario and allocating slots, two types of output files can be created. The summary table files reports overall statistics for allocated slots by cycle and constraint. The constraint used for each call to `allocate_slots` is listed after the summary table. The allocated slots file provides detailed information about each allocated pure parallel exposure slot.

## Summary Table

The summary table can be saved to a text file by specifying a path in the `summarize` method:

```python
scenario.summarize(path='example.txt')
```

The summary output file contains an ASCII representation of the summary table and the constraint used to allocate slots in each subset. The constraint for each subset is expressed as a SQL WHERE clause, not the original python expression provided to allocate_slots. Here is an example:

```
cycle pure_subset nslot nconfig nvisit hours
----- ----------- ----- ------- ------ -----
    1           0 19686    5196   1964  2175
    1           1  4578    1407    223   820
    2           0 16019    4232   1759  1842
    2           1  2307     764     72   320
    3           0 13773    3176   1529  2122
    3           1  3204     809    119   448
    4           0 17952    4463   1817  3023
    4           1  4024    1367    204   595
    5           0 16466    3965   1814  2281
    5           1  3534     962    144   708
Subset 1: WHERE (slot.inst != 'MIRI' AND visit.nconfig >= 4)
```

The summary table has multiple rows for each observing cycle. Each row within a cycle summarizes a subset of all pure parallel exposure slots. Each subset is the result an `allocate_slots` call, except for the row with 0 for `pure_subset` which summarizes the properties of all slots that were not allocated.

The summary table has the following columns:

Column | Description
--- | ---
`cycle` | Observing cycle of the prime visits (e.g., 1, 2, 3, 4, 5)
`pure_subset` | Subset created by an `allocate_slots` call (e.g., 1, 2, 3) or unallocated slots (i.e., 0)
`nslot` | total number of pure parallel exposure slots in the subset
`nconfig` | total number of pure parallel configurations in the subset
`nvisit` | total number of distinct prime visits in the subset
`hours` | total number of exposure hours available in the subset

## Allocated Slots

Information about allocated slots can be saved to a CSV file using the `save` method:

```python
scenario.save('example.csv')
```

The allocated slots output file has the following columns:

Column | Description
--- | ---
`cycle` | Observing cycle of the prime visit hosting the pure parallel slot (e.g., 1, 2, 3, 4, 5)
`visit_id` | Prime visit ID, which has the form pppppooovvv where ppppp is program number, ooo is observation number, and vvv is visit number (e.g., 02288003001)
`config_id` | Prime configuration ID, which has the form pppppooovvv_Tttcc where pppppooovvv is prime visit_id, T is `apt_target`, tt is `apt_tile`, and cc is `apt_config` (e.g., 02288003001_10106)
`altslot_id` | Alternate pure parallel slot ID, which has the form pppppooovvv_Tttcc_ee where pppppooovvv_Tttcc is `config_id` and `ee` is exposure number (e.g., 02288003001_10106_02)
`slot_id` | Pure parallel slot ID, which has the form pppppooovvv_PP where pppppooovvv is prime visit ID and PP is `apt_pointing` (e.g., 02288003001_0013)
`slot_dur` | Pure parallel slot duration in seconds (e.g. 129)
`ra` | Right ascension at the reference point in the prime (not the parallel) aperture in decimal degrees (e.g., 96.191444)
`dec` | Declination at the reference point in the prime aperture in decimal degrees (e.g., -45.363717)
`elat` | [BarycentricTrueEcliptic](https://docs.astropy.org/en/stable/api/astropy.coordinates.BarycentricTrueEcliptic.html) latitude at the reference point in the prime aperture in decimal degrees (e.g., -68.546159)
`glat` | [Galactic](https://astro-docs.readthedocs.io/en/latest/api/astropy.coordinates.Galactic.html#astropy.coordinates.Galactic) latitude at the reference point in the prime aperture in degrees (e.g., -23.395656)
`orient` | Observatory orientation angle (position angle of V3 axis) in degrees (e.g., 131.01), if specified by prime observer. Otherwise blank
`categ` | Prime program category (i.e., CAL, DD, ERS, GO, GTO, SURVEY)
`inst` | Prime instrument (i.e., MIRI, NIRCam, NIRISS, NIRSpec)
`mode` | Prime observing mode (i.e., Coron, FSS, IFU, Imaging, LRS, MOS, MRS, WFSS)
`excess_mb` | [Data excess](https://jwst-docs.stsci.edu/jwst-general-support/jwst-data-volume-and-data-excess#JWSTDataVolumeandDataExcess-DataExcessDataexcess) in MB for the visit. Data excess must be below 5000 MB after attaching pure parallels.
`apt_target` | Sequence number of a prime target in a [target group](https://jwst-docs.stsci.edu/jppom/targets/target-groups#gsc.tab=0) or 1 for a normal fixed target, assigned by APT not the observer (e.g., 1, 2, 3)
`apt_tile` | Sequence number of tiles in a mosaic or 1 if the prime observation is not a mosaic, assigned by APT (e.g., 1, 2, 3)
`apt_config` | Sequence number of instrument/exposure configurations within a prime visit, assigned by APT (e.g., 1, 2, 3)
`apt_pointing` | Sequence number of pointings on the sky within a prime visit, determined by APT (e.g., 1, 2, 3)
`pure_subset` |  Counter that increments with each call to `allocate_slots` (e.g., 1, 2, 3)
`pure_visit` | Counter that increments for each distinct prime visits in a `pure_subset` (e.g., 1, 2, 3)
`pure_config` | Counter that increments for each distinct `config_id` (e.g., 1, 2, 3)
`pure_slot` | Counter that increments for each pure parallel exposure slot (row in the table) in a `config_id`

# Input File

Instantiating an observing scenario with `Scenario()` reads information about pure parallel slots from a data file that is distributed with the `jwpure` package. Use the following commands in your `jwpure` environment to print the path to the local copy of the input file:

```python
$ python
>>> from jwpure.analyze import DEFAULT_SLOT_DATA_PATH
>>> print(DEFAULT_SLOT_DATA_PATH)
/.../jwst-pure-parallel/src/jwpure/data/pure_slots.csv
```

Alternatively, the input file can be downloaded directly from the `jwst-pure-parallel` [repository](https://github.com/spacetelescope/jwst-pure-parallel/blob/main/src/jwpure/data/pure_slots.csv).

The input file has 19 columns that are the same as the first 19 columns in the allocated slots output file (`cycle` through `apt_pointing`), but for all allocatable slots, not just allocated slots. Here are the first three lines of the file in a table:

cycle | visit_id | config_id | altslot_id | slot_id | slotdur | ra | dec | elat | glat | orient | categ | inst | mode | excess_mb | apt_target | apt_tile | apt_config | apt_pointing | apt_exposure
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
1 | 01176131001 | 01176131001_10101 | 01176131001_10101_01 | 01176131001_0001 | 1014 | 53.177215 | -27.701133 | -45.106710 | -54.368365 | 68.0714 | GTO | NIRCam | Imaging | -3195 | 1 | 1 | 1 | 1 | 1
1 | 01176131001 | 01176131001_10101 | 01176131001_10101_02 | 01176131001_0002 | 983 | 53.175446 | -27.701706 | -45.106720 | -54.370000 | 68.0714 | GTO | NIRCam | Imaging | -3195 | 1 | 1 | 1 | 2 | 2

For reference, here are the criteria used to generate the list of allocatable slots in `pure_slots.csv`:

- Observing cycle > 0, which excludes commissioning programs
- Prime visit does not already have a coordinated parallel
- Prime visit observes a fixed target, not a moving (solar system) target
- Prime [visit status](https://www.stsci.edu/jwst-program-info/visit-help/?program=2288#status) is not `SKIPPED`, `FAILED`, or `WITHDRAWN`
- Prime visit does not specify the `NO PARALLEL ATTACHMENTS` special requirement ([detailed rules](https://jwst-docs.stsci.edu/jppom/special-requirements/general-special-requirements/parallel-and-no-parallel-special-requirement-rules#gsc.tab=0))
- Prime visit has [data excess](https://jwst-docs.stsci.edu/jwst-general-support/jwst-data-volume-and-data-excess#JWSTDataVolumeandDataExcess-DataExcessDataexcess) <= 5000 MB, since no pure parallel (however small) may be attached to such visits
- Prime visit uses one of the following templates (also listed [here](https://jwst-docs.stsci.edu/jppom/parallel-observations/pure-parallel-observations#gsc.tab=0)):
  - MIRI Imaging
  - MIRI Low Resolution Spectroscopy (LRS) [with FULL subarray]
  - MIRI Medium Resolution Spectroscopy (MRS)
  - NIRCam Coronagraphic Imaging (Coron) [only certain calibrations exposures]
  - NIRCam Imaging
  - NIRCam Wide Field Slitless Spectroscopy (WFSS)
  - NIRISS Imaging
  - NIRISS Wide Field Slitless Spectroscopy (WFSS)
  - NIRSpec Fixed Slit Spectroscopy (FSS)
  - NIRSpec IFU Specotroscopy
  - NIRSpec MultiObject Spectroscopy (MOS)