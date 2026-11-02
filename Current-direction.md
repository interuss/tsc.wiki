Based on observations and user feedback, the active areas of development and areas the TSC believes are likely to provide the most impact are listed below.

The topic list here is an agenda item in [the weekly call](https://github.com/interuss/tsc#calendars-and-meetings).

1. DSS [application-level consensus](https://github.com/interuss/tsc/blob/main/investigations/crdb_migration/DSS%20Application-level%20consensus.pdf) mechanism implementation ([overview](https://github.com/interuss/dss/tree/master/pkg/raftstore#raftstore))
    1. [October 2026 update](https://github.com/interuss/dss/discussions/1805)
    1. [Gate 1: Performance fitness](https://github.com/interuss/dss/issues/1708)
    1. [Design document](https://github.com/interuss/dss/issues/1639) (awaiting review)
1. DSS performance improvements
    1. [Evict behavior](https://github.com/interuss/dss/issues/1717), [also echoed here](https://github.com/interuss/dss/issues/1813), especially as it relates to [SCD-NetRID interactions](https://github.com/interuss/dss/issues/1730) (release candidate available)
    1. CockroachDB usability optimizations: [split SCD/RID ranges](https://github.com/interuss/dss/issues/1833), [leaseholder visibility](https://github.com/interuss/dss/issues/1834)
    1. Deployment configurability: [resources](https://github.com/interuss/dss/issues/1731)
    1. Characterization of performance envelope with [standard benchmark / load test patterns to represent actual customer usage](https://github.com/interuss/monitoring/tree/main/monitoring/benchmarker/configurations/interuss/scd)
    1. [Connection pool size](https://github.com/interuss/dss/issues/1583)
1. [Automated testing execution speedup](https://github.com/interuss/monitoring/issues/1458) (parallelization of test scenarios)
    1. MVP complete: f3548_21 can run two participant-pairs tests in parallel (see f3548_self_contained)
    1. Nearing completion: Upgrade of f3548_21 to be more parallel-focused