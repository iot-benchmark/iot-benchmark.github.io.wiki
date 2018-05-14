This page describes the data schema used for this repository.
This is currently simply done as commented YAML.

# Profiles

## Element: profile

An IoT-Bench evaluation profile.
Consists in value assignments to a number of input parameters, as well as a selection of relevant output and observed metrics.
A commented example is given below:
```
uid: somepattern-4s                          # Unique ID for this profile
name: A given pattern, 4s                    # Brief textual description
description: >                               # Full textual description (markdown)
  This is a *markdown* description of the profile.
  Multiple lines are allowed, and so are:
    * Item lists
    * And basically any other markdown stuff
input-parameters:                            # Input parameter values. For now, textual
  traffic-pattern: Some pattern              # Pattern, in the space domain
  traffic-period: 4s                         # Traffic period. Single value or range (X--Y)
  traffic-payload: 8B                        # Traffic payload. Single value or range (X--Y)
observed-metrics: []                         # Selected observed metrics (must be measured)
output-metrics: [ e2e-pdr,                   # Selected output metrics (must be measured)
                  e2e-latency,
                  power,
                  link-prr ]
```

## Element: input parameter
An input parameter, for profiles.
Commented example below:
```
uid: traffic-pattern                    # Unique ID
name: Traffic Pattern                   # Brief textual description
description: >                          # Full markdown description
  The traffic pattern in space, e.g.:
    * "Data Collection"
    * "Many-to-many"
```

## Element: observed metric
An observed metric, for profiles.
Commented example below:
```
uid: ambient-interference                            # Unique ID
name: Ambient Interference                           # Brief textual description
description: >                                       # Full markdown description
  The measured ambient interference during the run.
```

## Element: output metric
An output metric, for profiles.
Commented example below:
```
uid: e2e-pdr                                   # Unique ID
name: PDR (%)                                  # Brief textual description
description: >                                 # Full markdown description
  The end-to-end Packet Delivery Ratio (PDR),
  at application-layer. In percent.
```

# Experimental results
Experimental results link a profile, testbed, protocol, to create a setup.
For each setup, a series of runs is provided.

## Element: testbed
Testbed are defined as follows:
```
uid: flocklab                                       # Unique ID
name: Flocklab                                      # Brief textual description
description: >                                      # Full markdown description
  This is a *markdown* description of the testbed.
www: https://www.flocklab.ethz.ch/                  # Web page URL
```

## Element: protocol
Protocols are defined as follows:
```
uid: protocol1                                       # Unique ID
name: Protocol 1                                     # Brief textual description
description: >                                       # Full markdown description
  This is a *markdown* description of the protocol.
```

## Element: setup
A setup links a profile with a testbed and protocol, and provides configuration information.
Commented example below:
```
uid: setup1                      # Unique ID for this setup
profile: somepattern-4s          # Associated profile (UID)
testbed: indriya                 # Associated testbed (UID)
protocol: protocol1              # Associated protocol (UID)
configuration: low power         # Textual description of the protocol configuration
description: >                   # Full markdown description of the setup
  This describes how the protocol was
  configured, and any other relevant aspect.
  This example showcases a low-power
  configuration for a given protocol.
```

## Element: run
A run reports on one execution of a setup.
Commented example below:
```
date: 2018-05-08 20:17:32            # Date of the run
nodes: [ 1, 2, 3, 4, 5, 6, 7, 8 ]    # Nodes involved

                                     # For each output/observed metric,
                                     # one entry per measurement. Depending
                                     # on what the metric defines, can be
                                     # e.g. per-node, per-packet, etc.
e2e-pdr: [ 99.7, 99.2, 98.7, 100, 99.5, 100, 98.2, 99.1 ]  
e2e-latency: [ 120, 170, 182, 152, 50, 280, 160, 100 ]
power: [ 1.05, 1.54, 1.20, 0.98, 2.43, 1.89, 1.45, 1.20 ]
link-prr: [ 70, 22, 31, 74, 91, 88, 78, 90 ]
```
