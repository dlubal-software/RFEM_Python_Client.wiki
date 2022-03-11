# General info
## How to query the model 
To query the model you start with initializing the connection. This can be done via `Model(False, "model_name")`. Then use any getter you need to retrieve the data. Our unit tests (RFEM_Python_Client/UnitTests/) are good examples of setting values and getting them back for checking correctness. But in the tests we use currently available (active) model, that is why you see just `Model()` there.
If you want to see all available model functions and types (prefix ns0:), just initialize class Model and then print(Model.clientModel). This is the easiest way SUDS module shows everything it recognizes.
