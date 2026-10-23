Welcome to the powsybl-dynawo wiki!

# Migration guides
  - [powsybl-dynawo 3.4.0](Migration-guide-v3.4.0)
  - [powsybl-dynawo 3.3.0](Migration-guide-v3.3.0)
  - [powsybl-dynawo 3.2.0](Migration-guide-v3.2.0)
  - [powsybl-dynawo 3.1.0](Migration-guide-v3.1.0)
  - [powsybl-dynawo 3.0.0](Migration-guide-v3.0.0)
  - [powsybl-dynawo 2.9.0](Migration-guide-v2.9.0)
  - [powsybl-dynawo 2.8.0](Migration-guide-v2.8.0)
  - [powsybl-dynawo 2.7.0](Migration-guide-v2.7.0)
  - [powsybl-dynawo 2.6.0](Migration-guide-v2.6.0)
  - [powsybl-dynawo 2.5.0](Migration-guide-v2.5.0)
  - [powsybl-dynawo 2.0.0](Migration-guide-v2.0.0)

# Getting started - Documentation

Please visit [[our documentation website|http://powsybl.org]] to get started.

# Developer's Guide

## Dynamic Simulation

### Supported models
Models are listed in [models.json](../../blob/main/dynawaltz/src/main/resources/models.json).  
The list is divided in categories each linked to a dedicated builder.  
#### Categories properties
* defaultLib : name of the default library  
* libs : list of dynawo libraries supported for this category  

The list is statically loaded via [ModelConfigLoader](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/builders/ModelConfigLoader.java) services and thus can be extended.  
#### Library properties
* lib: library name used in dynawo
* alias: name used in powsybl-dynawo instead of lib
* properties: dynamic model properties (synchronized, dangling, etc.)
* internalModelPrefix: used for dyd file creation  

### Dynamic model Builder List
#### Equipments
* BaseStaticVarCompensatorBuilder
* HvdcPBuilder
* HvdcVscBuilder
* GeneratorFictitiousBuilder
* SynchronizedGeneratorBuilder
* SynchronousGeneratorBuilder
* WeccBuilder
* GridFormingConverterBuilder
* LineBuilder
* StandardBusBuilder
* InfiniteBusBuilder
* TransformerFixedRatioBuilder
* BaseLoadBuilder
* LoadOneTransformerBuilder
* LoadTwoTransformersBuilder
* LoadOneTransformerTapChangerBuilder
* LoadTwoTransformersTapChangersBuilder
#### Automation Systems
* TapChangerAutomationSystemBuilder
* TapChangerBlockingAutomationSystemBuilder
* UnderVoltageAutomationSystemBuilder
* DynamicOverloadManagementSystemBuilder
* DynamicTwoLevelsOverloadManagementSystemBuilder
* PhaseShifterPAutomationSystemBuilder
* PhaseShifterIAutomationSystemBuilder

### Java classes naming convention
* Equipment: a dynamic model matching an IIDM equipment (generator, load, ...)
* Pure dynamic: a dynamic model without IIDM equipment (automation system or event)
* DefaultXXX: default dynamic model used when no dynamic model has been specified for an equipment required for macro connection
* XXXModel: dynamic model interface used for macro connection creation

### Add a new dynamic model
#### Add a model with an existing category and model creating the expected dyd info:
In [models.json](../../blob/main/dynawaltz/src/main/resources/models.json) add the new lib in the libs array (see [supported models](#supported-models))

### Add a new model with a existing category
If only some dyd properties differ from the existing models, it's easier to add a subclass model without creating a new category.
For example [controllable load](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/loads/BaseLoadControllable.java) differ from base load on DeltaP properties but use the same category and builder.

### Add an all new model
* Add a new model category with the new lib(s) and defaultLib in [models.json](../../blob/main/dynawaltz/src/main/resources/models.json)
* Add the following classes in [models package](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models):
    * A new builder linked to the new category extending [AbstractEquipmentModelBuilder](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/builders/AbstractEquipmentModelBuilder.java) or [AbstractAutomationSystemModelBuilder](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/automationsystems/AbstractAutomationSystemModelBuilder.java)
        * in [ModelConfigLoaderImpl::BUILDER_CONFIGS](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/builders/ModelConfigLoaderImpl.java) add a new BuilderConfig
        * add a new test case in [DefaultLibBuilderTest](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/builders/DefaultLibBuilderTest.java)
    * A new model extending [AbstractEquipmentBlackBoxModel](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/AbstractEquipmentBlackBoxModel.java) or [AbstractPureDynamicBlackBoxModel](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/AbstractPureDynamicBlackBoxModel.java)
        * add a new test in [xml package](../../blob/main/dynawaltz/src//test/java/com/powsybl/dynawaltz/xml)
* if the new model is an equipment, add the following classes:
    * Default model extending at least [AbstractDefaultModel](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/defaultmodels/AbstractDefaultModel.java)
    * Common interface between the default and dynamic model extending at least [Model](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/Model.java)
    * New [DefaultModelConfiguration](../../blob/main/dynawaltz/src/main/java/com/powsybl/dynawaltz/models/defaultmodels/DefaultModelConfiguration.java) enum type

