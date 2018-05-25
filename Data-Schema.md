This page describes the data schema used for this repository.
This is currently simply done as commented YAML.

# General structure

At its higher level, the benchmark is structured into four types of components
* [Profiles](#profiles)
* [Protocols](#protocols)
* [Experimental setups](#experimental-setups)
* [Results](#results)


## Profiles

An IoT-Bench profile is composed of
* An unique ID
* A list of input parameters and their value
* A list of output metrics to be reported
* A list of observable metrics to be reported

Plus optionally
* A name
* A textual description

Commented example
```
uid: somepattern-4s                      # Unique ID for this profile
name: A given pattern, 4s                # Brief textual description
description: >                           # Full textual description (markdown)
  This is a *markdown* description of the profile.
  Multiple lines are allowed, and so are:
    * Item lists
    * And basically any other markdown stuff
input-parameters:                        # Input parameter values. For now, textual
  traffic-pattern: Some pattern          # Pattern, in the space domain
  traffic-period: 4s                     # Traffic period. Single value or range (X--Y)
  traffic-payload: 8B                    # Traffic payload. Single value or range (X--Y)
observed-metrics: []                     # Selected observed metrics (must be measured)
output-metrics: [ e2e-pdr,               # Selected output metrics (must be measured)
                  e2e-latency,
                  power,
                  link-prr ]
```

## Protocols

A protocol description contains
* An unique ID

Plus optionally 
* A name
* A textual description
* Link to source code
* Link to articles and/or other resources

Commented example
```
uid: protocol1                                       # Unique ID
name: Protocol 1                                     # Brief textual description
description: >                                       # Full markdown description
  This is a *markdown* description of the protocol.
```

## Experimental Setups

An experimental setup description contains
* An unique ID
* A platform name
* A radio chip name
* An environment category: Testbed, Simulator, or Ad-hoc
* The environment ID, if defined

Plus optionally 
* A name
* A textual description

Commented example
```
uid: xpsetup1                                     # Unique ID
name: telosB_flocklab                             # Brief textual description
platform: TmoteSky                                # Platform name
chip: cc2420                                      # Radio chip name
env_category: testbed                             # Test environment category
env_id: flocklab                                  # Test environment ID if defined 
description: >                                    # Full markdown description
  This is a *markdown* description of the experimental setup.
```

## Results
An IoT-bench result contains
* An unique ID
* A profile ID
* A protocol ID
* An experimental setup ID
* A set of run IDs

Plus optionally 
* A name
* A textual description, with a free label (e.g., high bandwidth) or by reporting the values of key parameters (e.g., LWB_ROUND_PERIOD = 1)
* A testbed configuration file (e.g., Flocklab XML template)
* The complete list of node IDs (only relevant for testbeds)
* A simulation file, if you report results from Cooja or Renode or ...
* A source code repo URL with the commit ID from your test
* ... anything else relevant


---
---
---
---
---
Everything below is WiP
---
---
---
---
---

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
