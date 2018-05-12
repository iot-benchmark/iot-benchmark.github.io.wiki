This page describes the data schema used for this repository.
This is currently simply done as commented YAML.

# Profiles

## Element: profile
An IoT-Bench evaluation profile.
Consists in value assignments to a number of input parameters, as well as a selection of relevant output and observed metrics.
A commented example is given below:
```
uid: somepattern-4s                                              # Unique ID for this profile
name: A given pattern, 4s                                        # Brief textual description
description: >                                                   # Full textual description (markdown)
  This is a *markdown* description of the profile.
  Multiple lines are allowed, and so are:
    * Item lists
    * And basically any other markdown stuff
input-parameters:                                                # Input parameter values. For now, textual.
  traffic-pattern: Some pattern (space domain)
  traffic-period: 4s
  traffic-payload: 8B
observed-metrics: []                                             # Selected observed metrics (must be measured)
output-metrics: [ e2e-pdr, e2e-latency, power, link-prr ]        # Selected output metrics (must be measured)
```

## Element: input paramters

## Element: observed metric

## Element: output metric

# Experimental results

## Element: testbed

## Element: protocol

## Element: setup

## Element: run
