## Metrics / Parameter

Both tools select a whole set of different metrics, but to start with a comparison we should select a few to start with. The following table describes the columns (with parameters, e.g., used CPU cores and measured metrics) of the simple result format both tools should produce for comparison.

In this example, `vnf0` is the Suricata VNF we agreed to use.

| Col. name | Unit | Description |
| --- | --- | --- |
| `param_vnf0_cmdstart`| string | Shell command used to start Suricata inside the container |
| `param_vnf0_cpubw` | float(`0 - 1.0`) | CPU bandwidth (CPU time) allocated to Suricata container |
| `param_vnf0_cpuset`| xx |
| `param_vnf0_memmax`| xx |
| `param_agent0_cmdstart`| xx |
| `param_repetition`| xx |
| `param_exptimelimit`| xx |
| `metric_vnf0_eth_input_rx_bytes`| xx |
| `metric_vnf0_suricata_bytes`| xx |
| `metric_vnf0_suricata_dropped`| xx |
| `metric_vnf0_suricata_drops`| xx |
| `metric_vnf0_suricata_packets`| xx |
