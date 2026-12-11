## Retro compatibility break with Dynawo 1.7.0
The following models will not work in Dynawo 1.7 :

- WT4AWeccCurrentSource
- WT4BWeccCurrentSource

Use the [3.4.0](https://github.com/powsybl/powsybl-dynawo/releases/tag/v3.4.0) release in order to use them in simulation.


## Remove default models
Remove `defaultLib` in models.json files referenced in `ModelConfigLoader` implementation.
Remove the following methods in `AbstractDynamicModelBuilder` sub classes:

-  `of(Network)`
- `of(Network, ReportNode)`
- `getDefaultModelInfo()`


## Report node in model configs
`ModelConfigs::getModelConfig(String modelName)`
is replaced with 
`ModelConfigs::getModelConfig(String modelName, ReportNode reportNode)`


## Inverted properties in HVDC
Handle `inverted` in constructor for classes extending  `BaseHvdc` and `HvdcDangling`:
For `BaseHvdc`:
`BaseHvdc(HvdcLine hvdc, String parameterSetId, ModelConfig modelConfig, HvdcVarNameHandler varNameHandler) `
to
`BaseHvdc(HvdcLine hvdc, String parameterSetId, ModelConfig modelConfig, HvdcVarNameHandler varNameHandler, boolean inverted) `


For `HvdcDangling`:
`HvdcDangling(HvdcLine hvdc, String parameterSetId, ModelConfig modelConfig, HvdcVarNameHandler varNameHandler, TwoSides danglingSide)`
to 
`HvdcDangling(HvdcLine hvdc, String parameterSetId, ModelConfig modelConfig, HvdcVarNameHandler varNameHandler, TwoSides danglingSide, boolean inverted)`

In HVDC builders use `AbstractHvdcBuilder::calculateInverted()` instead of `inverted` directly.


## Parameters adder
Replace `BlackBoxModel` `createDynamicModelParameters(Consumer<ParametersSet>)` with `createDynamicModelParameters(ParametersAdder)`.
Replace `AbstractEvent` `createEventSpecificParameters` with direct implementation of `createDynamicModelParameters(ParametersAdder)`.


Replace `LoadVariationModels` `createFrom(BlackBoxModelSupplier, LoadVariationAreaAutomationSystem, Consumer<ParametersSet>, ParametersSet, String, ReportNode)`
with `createFrom(BlackBoxModelSupplier, LoadVariationAreaAutomationSystem, ParametersAdder, ParametersSet, String, ReportNode)`


Replace `ContingencyEventModelsFactory` `createFrom(List<Contingency>,double, Network, BlackBoxModelSupplier, Predicate<String>, ReportNode`
with `createFrom(List<Contingency>,double, Network, BlackBoxModelSupplier, Predicate<String>, DynawoSimulationParameters, ReportNode`