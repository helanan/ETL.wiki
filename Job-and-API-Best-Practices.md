# Best Practices

1. If there is a requirement to perform an insert or update on an operational data store table(s), where we are storing a large number of records, use the below approach:

 1. Load data into the global temp tables. Global temp tables in the operational data store are created with the same structure as the target table.
 2. Merge the data with the target table.

2. If there is a requirement to fetch data from an API and update the operational data store table(s), follow the below approach:

 1. Create an API to update the operational data store tables and receive a `success` or `failure` response from the API.
 2. Create a process to pull the data from the source API and send it to the target API (point 1). The process should handle the response from the target API and mark the corresponding data in the source API for rejects or reprocessing.

3. Use `http.client.HTTPSConnection(host, port=None, key_file=None, cert_file=None, [timeout, ]source_address=None, *, context=None, check_hostname=None, blocksize=8192)` to enable streaming of data to and from the API if custom error handling is required for the API being called.

4. Initialize all reject hashes at the beginning of the process if these hashes will be linked with other hashes. This would avoid any process failures due to a hash not being initialized when there is no data being rejected.
 5. Rejects should be handled and flush out in the logs/error tables/emails depending on the criticality of the rejected records for the below scenarios
    * Any API Calls 
    * When using the python schema library
    * Database inserts or updates
    * Conversion type issues
6. If data is present in multiple tables in the same database, a database join performs better when compared with a `map()` join. A `map()` join may be used if the lookup data is very small (~1000). For a large dataset lookup in the destination database, either the lookup table needs to be copied to the main database or a staging table needs to be created in the destination database, and the lookup occurs locally in both cases.
7. Perform XML/JSON schema validation for any API call.
8. Our goal is to avoid exceptions. Every exception is costly on both CPU and Memory. The team should rely on the "Die on Error" for previously unknown errors and code for all the known errors with data and provide specific error on what data is incorrect and handle rejects. 
9. Always reuse existing DB connections. If there are multiple I/O going to the same DB, there needs to be a Connection object.
1. All Hashes should be cleared at the end of the process. This is critically important in the case of a child process that is NOT run as a separate process ([multi-processing reference](https://docs.python.org/2/library/multiprocessing.html)).
1. If we are supporting transactional systems, tables should also be transactional in nature. Truncate and reload (such as persistent work tables) are not transactional processes and must be avoided in all designs if possible.
1. If there is a `map()` lookup on a table that has large number of records, then implement `filter()` in the lookup to limit the data by passing an appropriate parameter like date, store etc.
1. Parallel Processing for multiple child processes may be achieved using multiprocessing modules and defining the parallel execution ([multi-processing module reference](https://docs.python.org/3/library/multiprocessing.html)).
