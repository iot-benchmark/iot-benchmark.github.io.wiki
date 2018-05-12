This page describes the data schema used for this repository.
This is currently simply done as commented YAML.

# Profiles

## Element: profile

An IoT-Bench evaluation profile.
Consists in value assignments to a number of input parameters, as well as a selection of relevant output and observed metrics.
A commented example is given below:
```
uid: somepattern-4s                                   # Unique ID for this profile
name: A given pattern, 4s                             # Brief textual description
description: >                                        # Full textual description (markdown)
  This is a *markdown* description of the profile.
  Multiple lines are allowed, and so are:
    * Item lists
    * And basically any other markdown stuff
input-parameters:                                     # Input parameter values. For now, textual.
  traffic-pattern: Some pattern (space domain)
  traffic-period: 4s
  traffic-payload: 8B
observed-metrics: []                                  # Selected observed metrics (must be measured)
output-metrics: [ e2e-pdr,                            # Selected output metrics (must be measured)
                  e2e-latency,
                  power,
                  link-prr ]
```

## Element: input parameter
An input parameter for profiles.
Commented example below:
```
uid: traffic-pattern
name: Traffic Pattern
description: >
  The traffic pattern in space, e.g.:
    * "Data Collection"
    * "Many-to-many"
```

## Element: observed metric
```
uid: ambient-interference
name: Ambient Interference
description: >
  The measured ambient interference during the run.
```

## Element: output metric
```
uid: e2e-pdr
name: PDR (%)
description: >
  The end-to-end Packet Delivery Ratio (PDR), at application-layer.
  In percent.
```

# Experimental results

## Element: testbed
```
uid: flocklab
name: Flocklab
description: >
  This is a *markdown* description of the testbed.
www: https://www.flocklab.ethz.ch/
```

## Element: protocol
```
uid: protocol1
name: Protocol 1
description: >
  This is a *markdown* description of the protocol.
```

## Element: setup
```
uid: setup1
profile: somepattern-4s
testbed: indriya
protocol: protocol1
configuration: low power
description: >
  This describes how the protocol was configured,
  and any other relevant aspect.
  This example showcases a low-power configuration for a given protocol.
```

## Element: run
```
date: 2018-05-08 20:17:32
nodes: [ 1, 2, 3, 4, 5, 6, 7, 8 ]
e2e-pdr: [ 99.7, 99.2, 98.7, 100, 99.5, 100, 98.2, 99.1 ]
e2e-latency: [ 120, 170, 182, 152, 50, 280, 160, 100 ]
power: [ 1.05, 1.54, 1.20, 0.98, 2.43, 1.89, 1.45, 1.20 ]
link-prr: [ 70, 22, 31, 74, 91, 88, 78, 90 ]
```
