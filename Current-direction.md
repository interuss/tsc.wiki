Based on observations and user feedback, the active areas of development and areas the TSC believes are likely to provide the most impact are listed below.

The topic list here is an agenda item in [the weekly call](https://github.com/interuss/tsc#calendars-and-meetings).

1. DSS [application-level consensus](https://github.com/interuss/tsc/blob/main/investigations/crdb_migration/DSS%20Application-level%20consensus.pdf) mechanism implementation ([overview](https://github.com/interuss/dss/tree/master/pkg/raftstore#raftstore))
    1. [Gate 1: Performance fitness](https://github.com/interuss/dss/issues/1708)
    1. [Design document](https://github.com/interuss/dss/issues/1639) (awaiting review)
1. DSS performance improvements
    1. [Evict behavior](https://github.com/interuss/dss/issues/1717)
    1. Deployment configurability: [resources](https://github.com/interuss/dss/issues/1731), [liveness probe](https://github.com/interuss/dss/issues/1732)
    1. [Standard benchmark / load test patterns to represent actual customer usage to sufficiently high fidelity](https://github.com/interuss/monitoring/issues/1724) (complete)
    1. Characterization of performance envelope
    1. [Connection pool size](https://github.com/interuss/dss/issues/1583)
1. [Automated testing execution speedup](https://github.com/interuss/monitoring/issues/1458) (parallelization of test scenarios)
    1. MVP complete: f3548_21 can run two participant-pairs tests in parallel (see f3548_self_contained)
    1. In progress: Upgrade of f3548_21 to be more parallel-focused ([monitoring#1814](https://github.com/interuss/monitoring/pull/1814), [monitoring#1816](https://github.com/interuss/monitoring/pull/1816), [monitoring#1817](https://github.com/interuss/monitoring/pull/1817))