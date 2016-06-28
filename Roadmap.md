## Alpha 9 (fixed)

1. ~~Improve routes registering process to be able to change the order of the routes and to add routes from the main web application (not it is possible using extensions only).~~

## Alpha 8 (fixed)

## Alpha 7 (fixed)

1. ~~Fix application web root (not it is set to / instead of /wwwroot).~~

## Alpha 6 (fixed)

1. ~~Check extensions directory existence (now it throws IO exception instead)~~.
2. ~~Option to specify path of the extensions directory in the configuration (now it is hardcoded). The same way it is done for connection string in ExtCore.Data, I think.~~
3. ~~PostgreSQL database support.~~
4. ~~Split ExtensionManager into two classes: AssemblyContainer and ExtensionManager (names should be reviewed). AssemblyContainer will only be used to store all available assemblies, returned by AssemblyManager.GetAssemblies(), for global access. ExtensionManager will be used to get one/many implementation/instance of the given type. It is common use case so it will reduce code duplication (especially inside ExtCore.Data extension).~~