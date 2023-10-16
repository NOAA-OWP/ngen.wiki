# Ngen Partition Generator

The Ngen Partition Generator is a tool designed to create. a partition table from a set of hydrofabric nexuses and catchments. This partition file allows parallel execution of the model framework. The partition process also can allow only a subset of catchments or nexuses to used in a parallel run.

### Tool Syntax

The Partition Generator is a command line tool with the following syntax:

partitionGenerator <catchment-datafile> <nexus-datafile> <output-partition-file> <number-of-partitions> <catchment-subset-ids> <nexus-subset-ids>