# EPICS
The DAQ monitoring channels have the prefix `Mu2e`, followed by TDAQ_system, so `TDAQ_crv` for the CRV stand-alone DAQ.



## EPICs settings


### Metric Manager Settings (EPICS)
* channel_name_prefix: this will add the system prefix; for the mu2e systems, this needs to be present and set to `Mu2e`; the `TDAQ_crv` part doesn't need to be specified; it will be added by default 
* subsystem: only used for the artdaq epics channels (in the `MetricAlarmThresholdsLink`) used to generate the .dbg files from the otsdaq settings. If present, it sets the subsystem field in the .dbg files. The Mu2e should not be part of the .dbg files because it's added by our ioc. For mu2e, we should not specify this parameter. In this case, `TDAQ_subsystem` is used (as needed to match our conventions)