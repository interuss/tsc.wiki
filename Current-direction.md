Based on observations and user feedback, the active areas of development and areas the TSC believes are likely to provide the most impact are listed below.

The topic list here is an agenda item in [the weekly call](https://github.com/interuss/tsc#calendars-and-meetings).

1. DSS performance improvements
    1. Release candidate ([#1614](https://github.com/interuss/dss/issues/1614))
        1. Performance issue with [#1523](https://github.com/interuss/dss/pull/1523); time-based notification index instead?
    1. [Benchmark tool](https://github.com/interuss/monitoring/issues/1566) to evaluate performance in a representative, standard way
    1. Benchmark / load test patterns to represent actual customer usage to sufficiently high fidelity
    1. Characterization of performance envelope
1. DSS [application-level consensus](https://github.com/interuss/tsc/blob/main/investigations/crdb_migration/DSS%20Application-level%20consensus.pdf) mechanism implementation ([overview](https://github.com/interuss/dss/tree/master/pkg/raftstore#raftstore))
1. Automated testing execution speedup (parallelization of test scenarios)
1. Automated test suites for U-space services verification

For additional discussion Aug 11:

* Test coverage for flag-gated behavior re: [#1615](https://github.com/interuss/dss/issues/1615)