This is place for general information, quick tips and fast help. Refer to our documentation section (./docs) for extensive info.

## How to query the model 
To query the model you start with initializing the connection. This can be done via `Model(False, "model_name")`. Then use any getter you need to retrieve the data. Our unit tests (RFEM_Python_Client/UnitTests/) are good examples of setting values and getting them back for checking correctness. But in the tests we use currently available (active) model, that is why you see just `Model()` there.

If you want to see all currently available model functions and types, just `print(Model.clientModel)`. This is the easiest way SUDS module shows everything it recognizes. Even easier is to look at methods and types for [model](https://github.com/Dlubal-Software/RFEM_Python_Client/wiki/Model-methods-and-types) and [application](https://github.com/Dlubal-Software/RFEM_Python_Client/wiki/Application-methods-and-types) in our Wiki. It can be outdated with the new development, meaning new functions will be added.
