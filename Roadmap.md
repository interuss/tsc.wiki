Based on observations and user feedback, the TSC believes the most impactful areas for development include the below in rough order of impact.

1. Support usage and operationalization
    * Fix issues in automated testing and DSS as they are identified
    * Support users running automated testing and deploying DSS instances
2. [Develop SCD automated tests](https://github.com/interuss/monitoring/issues/274) to an initial MVP level
3. [Ease deployment of DSS](https://github.com/interuss/dss/issues/874)
4. [Build RID automated tests](https://github.com/interuss/monitoring/issues/249) from the current MVP level to full coverage
    * Focus on migrating [`prober`](https://github.com/interuss/monitoring/tree/main/monitoring/prober) tests to the uss_qualifier framework will allow deprecation and removal of `prober` tool
