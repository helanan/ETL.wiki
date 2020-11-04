## Flow-Based Process Design

1. Flow-based programming design should be implemented for most new interfaces/development ([Reference to Python Flow-based Examples](https://wiki.python.org/moin/FlowBasedProgramming)).
2. All transformations should be performed in the `python map()` component and transformation logic within a SQL query should be avoided
3. All fields must be validated using the python schema library ([Python Schema Reference](https://pypi.org/project/schema/)) if the source data type is not the same as the destination data type.
4. All processes should implement logging, for example, `logging.StreamHandler(stream=None)`, `logging.FileHandler(filename, mode='a', encoding=None, delay=False, errors=None)`, `class logging.NullHandler`, `logging.handlers.WatchedFileHandler(filename, mode='a', encoding=None, delay=False, errors=None)` ([reference](https://docs.python.org/3.0/library/logging.html)).
5. Use `logging.error(msg, *args, **kwargs)` with an associated message.
6. All DB connections should be initiated with `connect( parameters... )` and disconnect with the `.close()` connection method. Commits should always occur using `.commit()` at the end of a process. The rollback method `.rollback()` can occur in any part of the process as long as the connection is NOT CLOSED anywhere else except in the final stage of the process.
7. Always define and use all input columns in their native format.
8. XML, JSON or Flat File = Each field should be handled as a string and converted only when needed.
9. Process design should always consider parallelism by breaking them as independent child processes.
10. When dealing with large data sets that need incremental pulls, the process design should always consider a looping option that would process the records in batches during the same run and also provide more control for support.
11. Job design should include an API that would allow for support reasons, to ignore a certain record (key column) in the event of any unknown or new data issue once in the production environment.
12. Any enhancement/fixes to a job in the production environment, should be added with the appropriate GIT number in the code description.
13. All API payload/response date fields should be specified in ISO8601 format.

## Query Based Process Design
1. Query Based design when dealing with the data warehouse should implement the Delete/Insert strategy instead of update, only when the number of records is more than 100,000 (due to performance degradation when dealing with larger recordsets).
2. Any enhancement/fixes to a process in the production environment, should be added with the appropriate GIT number in the process description.