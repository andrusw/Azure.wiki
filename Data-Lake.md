# Synopsis

## Data Lake Analytics
* Is serverless (easy to get started & administrate) versus:
   * Hadoop (Iaas) 
   * HDInsight (PaaS) 
   * Databricks (PaaS)
  
* Uses U-SQL - a combination of SQL like syntax with C# data types and functions.
 
* Sets up a catalog (database like)
   * Can store common use ETL processes in stored procedures & functions
   * Can write your own C# scripts and save them as callable functions (like SQL-CLR)

* Good for 
   * non-relational/IoT type data
   * unusual datasets
   * ELT processing
   * low-cost storage/archival of data 

* Practical file size is between 250MB - 2GB

* Can use Visual Studio to save project, run jobs, investigate, etc..

## Storage

### Blob
* No folder structure, just simulated and are part of the URI.
* No folder level security
* No Performance optimizations
* Data replication and redundancy options available
* Available in all regions globally
* Hot/cold/archive tiers
* Lifecycle management
* Metadata (key/value pairs)
### Data Lake Gen 1
* Hierarchical files within folders
* Fine-grained folder level security
* Hadoop & Big data optimizations
* Parallelized read/write
* Scaled out over multiple nodes
* Low latency writes with I/O throughput
* No file size limit
### Data Lake Gen 2
* Features from both Blob & Gen1
* Hierarchical Namespace (HNS)
* Same service as Azure Storage
* File size limit of 4.77 TB

# Setup


# U-SQL


