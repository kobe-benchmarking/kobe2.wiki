In the simplest setup, the complete experiment executes within a single process and all communication takes place via direct parameter passing.

Execution steps and information flow

* The user executes the KOBE Orchestrator, passing to it a YAML   file that specifies the experiment.
* The KOBE Orchestrator dynamically imports the KOBE Wrappers for the ML systems participating in the experiment. The user must have
  priorly ensured that these are installed in the KOBE Orchestrator's environment.
* The KOBE Orchestrator uses the Wrapper API to carry out the experiment. The Orchestrator communicates to the Wrappers the locations of the data needed for the experiment, and each Wrapper instantiates the appropriate loader for the system it wraps. Data locations might be remote, in which case the Orchestrator is responsible for fetching and making available as local files.
* Benchmarking measurements are recorded by each Wrapper and the results are written to the local filesystem. The location is provided
  to the Wrapper by the Orchestrator and is unique for each run.
* The KOBE Reporter collects, collates, and processes the benchmarking measurements from the different systems to calculate
  metrics and prepare a unified experiment report for the complete experiment.

  
