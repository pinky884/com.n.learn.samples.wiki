Chapter 4 Notes:
**DataFrame vs DataSets**

Dataframes are untyped where as Datasets are typed. 
* DataFrames also check the data against the its schema but the checks are done during run time.
* Datasets check the data against its schema during compile time only. Due to this, datasets are enabled/supported on Java virtual machine(JVM) languages - scala or java and we specify types using case types or java bean classes.

For Spark(in scala), dataframes are nothing but datasets of type 'Row'.
The 'Row' type is spark's internal representation of its optimized in memory format which is of high performance for data computation.
This format makes for highly specialized and efficient computation because rather than using JVM types, which can cause high garbage-collection and object instantiation costs, Spark can operate on its own internal format without incurring any of those costs.

For spark(in pyspark or R), everything is a dataframe so we always operate in optimized format.