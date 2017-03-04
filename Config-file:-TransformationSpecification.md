# TransformationSpecification (config file XML element)
A transformation specification is used to group a set of dataset mappings.

There should always be at least one TransformationSpecification XML element in the XML config file.

The following attributes are available on the TransformationSpecification XML element:

### name (mandatory)
Name of the transformation specification. It's possible to have multiple transformation specifications in a single mapping config file. The name should be unique.

In the DAX.IO.BatchRunner you can specify which transformation specifications to run (by specifying a list of names).

### dataReader (mandatory)
Which data writer specification to use.

### dataWriter (mandatory)
Which data reader specification to use.

### trimAllStringValues (optional)
Setting this attribute to true, and all string values will be trimmed before they are written to the data writer.

### suppressEmptyStringValues (optional)
Setting this attribute to true, and all string values that is blank or blank after being trimmed will be suppressed. That is, they will not be transferred to the output data set.

### logFileName (optional)
Setting this attribute to a filename, and all logging for this particular transformation specification will be put in the file specified.