This page describes the data schema used to structure the IoTBench repository. 

An IoTBench [result](#results) links together four [top-level components](#top-level-components): an application [profile](#profiles), a [protocol](#protocols) under test, the [experimental setup](#experimental-setups), and the data collected across a set of [runs](#runs).  

The profile and experimental setup top-level components are themselves built atop [base components](#base-components).

All components are made of a minimal set of compulsory fields, plus an open list of optional ones.
Currently, everything is written using commented YAML.

# IoTBench overview
```
Result ----- Profile -------- Input parameter  
	  |                |- Observed metric  
	  |                |- Output metric  
	  |  
	  |- Protocol  
	  |  
	  |- Exp. setup ----- Radio  
	  |                |- Platform  
	  |                |- Environment  
	  |  
	  |- { Run }  ------- Timestamp  
		           |- Values for observed metric  
		           |- Values for output metric  
```

# Top-level components

The IoTBench repository is meant to be a collection of [results](#results). Results links together
* [Profiles](#profiles)
* [Protocols](#protocols)
* [Experimental setups](#experimental-setups) and 
* [Runs](#runs)


## Results

An IoTBench _result_ is the association of the experimental data collected and the complete (and formalized) description of the experiment.  
The result component contains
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
profile_id: somepattern-4s               # Unique ID for this profile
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
protocol_id: protocol1                               # Unique ID
name: Protocol 1                                     # Brief textual description
description: >                                       # Full markdown description
  This is a *markdown* description of the protocol.
```

## Experimental Setups

An experimental setup description contains
* An unique ID
* A platform ID
* A radio chip ID
* An environment category: Testbed, Simulator, or Ad-hoc
* The environment ID, if defined

Plus optionally 
* A name
* A textual description

Commented example
```
setup_id: xpsetup1                                # Unique ID
name: telosB_flocklab                             # Brief textual description
platform_id: tmote                                # Platform name
radio_id: cc2420                                  # Radio chip name
env_category: testbed                             # Test environment category
env_id: flocklab                                  # Test environment ID if defined 
description: >                                    # Full markdown description
  This is a *markdown* description of the experimental setup.
```

## Runs
The _run_ component contains the actual data that has been collected during a given experiment.  
It contains
* A unique ID
* A timestamp
* The values of all observed metrics
* The values of all output metrics

Plus optionally,
* A textual description

Commented example
```
run_id: data-col1\_lwb\_telosB\_flocklab\_01 	# Unique ID
timestamp: 2018-05-08 20:17:32            		# Date of the run
	# For each output/observed metric,
	# one entry per measurement. Depending
	# on what the metric defines, can be
	# e.g. per-node, per-packet, etc.

	> Observed metrics
number-nodes: 8									# Number of nodes involved
	> Output metrics
e2e-pdr: [ 99.7, 99.2, 98.7, 100, 995, 100, 98.2, 99.1 ]
e2e-latency: [ 120, 170, 182, 152, 50, 280, 160, 100 ]
power: [ 1.05, 1.54, 1.20, 0.98, 2.43, 1.89, 1.45, 1.20 ]
link-prr: [ 70, 22, 31, 74, 91, 88, 78, 90 ]
```

# Base components

The overview section above describes the four top-level components structuring the IoTBench repository - [Profiles](#profiles), [Protocols](#protocols), [Experimental setups](#experimental-setups), and [Results](#results). Those components are built atop base components which are listed and described in this section.

## Profile - Base components

> _A profile is a possibly partial assignment of concrete values to input parameters, and a precise definition of observed and output metrics to be measured._

To enable accurate comparison of results, IoTBench formalizes [input parameters](#input-parameters), [observed metrics](#observed-metrics), and [output metrics](output-metrics), their mapping to the profiles, and how the metrics should be computed.

### Input parameters
An input parameter, for profiles.

[example to update]
Commented example
```
uid: traffic-pattern                    # Unique ID
name: Traffic Pattern                   # Brief textual description
description: >                          # Full markdown description
  The traffic pattern in space, e.g.:
    * "Data Collection"
    * "Many-to-many"
```

### Observed metrics
An observed metric, for profiles.

[example to update]
Commented example
```
uid: ambient-interference                            # Unique ID
name: Ambient Interference                           # Brief textual description
description: >                                       # Full markdown description
  The measured ambient interference during the run.
```

### Output metrics
An output metric, for profiles.

[example to update]
Commented example
```
uid: e2e-pdr                                   # Unique ID
name: PDR (%)                                  # Brief textual description
description: >                                 # Full markdown description
  The end-to-end Packet Delivery Ratio (PDR),
  at application-layer. In percent.
```

## Experimental setup - Base components

The same protocol running against the same profile will lead to different results on different experimental setups. Thus, fairly comparing IoTBench results requires to clearly specify the setup used to produce a given result. 
Looking for a balance between usability and accuracy, IoTBench formalizes a setup as a [radio](#radio), a [platform](#platform), and an [environment](#environment).

### Radio

The _radio_ components describes the radio front-end used for an experiment. It has to be the same on all nodes. The radio component contains
* An unique ID
* A link to the data sheet

Plus optionally
* A name
* A textual description
* The modulation scheme
* A link to the data sheet
* ... etc. 

Commented example
```
radio_id: cc2420                                  # Unique ID
name: TI CC2420                                  # Brief textual description
description: >                                 # Full markdown description
  ChipCom from Texas Instrument. 
  Compatible with the IEEE 802.15.4 standard.
  Radio chip embedded on the Tmote Sky (TelosB).
```

### Platform

A platform (or _mote_) is a physical device used for an experiment. The platform component contains
* An unique ID
* A radio ID
* A link to the platform description

Plus optionally 
* A name
* A textual description
* A link to the manufacturer if commercially avaiable
* ... etc. 

> Having both _platform_ and _radio_ components enables one to 
> - compare different platforms featuring the same radio (only the radio is fixed)
> - do platform-specific comparisons (the whole platform is fixed)

Commented example
```
platform_id: tmote			# Unique ID
radio_id: cc2420  			# Embedded radio chip ID
name: Tmote Sky				# Brief textual description
```

### Environment

The environment describes how the experiment is physically conducted. IoTBench formalizes three categories of environment: a [testbed](#testbed), a [simulator](#simulator), and an ad-hoc network.
The testbed and simulator categories are reserved for publically accessible environments (be it a physical testbed or some software). All other experiemental setups belong to the `ad-hoc` cotegory.

A environment component contains
* A unique ID
* The environment category (`testbed`, `simulator`, or `ad-hoc`)

If the category is `testbed`
* A link to the testbed interface

If the category is `simulator`
* A link to the simulator software
* A version of the software

Plus optionally
* A name
* A textual description

Commented example
```
env_id: flocklab                                       # Unique ID
env_category: testbed
name: Flocklab                                      # Brief textual description
description: >                                      # Full markdown description
  This is a *markdown* description of the testbed.
www: https://www.flocklab.ethz.ch/                  # Web page URL
```