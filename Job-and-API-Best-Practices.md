# Best Practices

1. In case of requirement to perform insert or update on ODS tables storing large number of records, use the below approach

 1. Load data into Global temp tables. Global temp tables in ODS is created with same structure as the target table.
 1. Merge the data with the target table

1. If there is a requirement to fetch data from API and update the ODS tables, Please follow the below approach

 1. Create an API to update the ODS tables. Return success/failure response from the API
 1. Create job to pull the data from source API and send it to the target API (point 1).Job should handle response from target API and mark the corresponding data  in the source API for reject/reprocessing
                
1. Use routines.https instead of tRestClient to enable streaming of data to/from API if custom error handling is required for the API being called (For e.g. Param API). 
1. Initialize all reject hashes at the beginning of the job, if these hashes will be linked with other hashes. This would avoid any job failure due to hash not being initialized when no reject data.
1. Rejects should be handled and flush out in logs/error tables/emails depending on criticality of the rejected records for below scenarios
    * Any API Calls 
    * Using tSchemaComplianceCheck 
    * DB insert/update
    * Using tConvertType to capture any type conversion issue.

1. If data is present in multiple tables in the same database, DB join performs better when compared to a tMap join. tMap join may be used if lookup data is very small (~1000) . For large dataset lookups in destination database, either the lookup table needs to be copied to Talend DB or a stage table needs to be created in the destination database and looking occurs locally in both cases.

1. Perform XML/JSON schema validation for any API call.

1. Always uncheck "Die on Error" for any component or use the tDie to die. tOracle* and tNetezza* components will however need the "Die on Error" in certain cases as the error is not thrown by the component in specific scenarios.
 * tOracleRow and tNetezzaRow will need it always. The component expects the developer to handle all the errors 
 * tOracleOutput* and tNetezzaOutput* will need it if the Bulk/Batch option is used. In other cases, the reject can be used to handle errors. 
 * NOTE: The goal is to avoid exceptions. Every exception is costly on both CPU and Memory. The team should rely on the "Die on Error" for previously unknown errors and code for all the known errors with data and provide specific error on what data is incorrect and handle rejects. 

1. Always reuse existing DB connections. If there are multiple tOracleInput/Output going to the same DB, there needs to be a Connection object.
1. All Hashes should be cleared at the end of the job. This is critically important in the case of a child job that is NOT run as a separate process.
1. Since DI is supporting transactional systems, tables should also be transactional in nature. Truncate and reload (such as persistent work tables) are not transactional processes and must be avoided in all designs if possible.
1. If there is a tMap lookup on a table that has large number of records, then implement a filter in the lookup to limit the data by passing an appropriate parameter like date, store etc.
1. Parallel Processing for multiple child jobs may be achieved using tFlowToIterate and defining the parallel execution.
