## Remove controllable property and class for load
The `BaseLoadControllable` class has been removed, use `BaseLoad` instead.
The property `CONTROLLABLE` in `BASE_LOAD` category is now ignored, `BaseLoad` are controllable by default.

## `MacroConnectionsAdder` constructor refactor
`MacroConnectionsAdder` constructor 
```
MacroConnectionsAdder(
  Function<String, BlackBoxModel> dynamicModelGetter,
  Function<String, BlackBoxModel> pureDynamicModelGetter,
  Consumer<MacroConnect> macroConnectAdder,
  BiConsumer<String, Function<String, MacroConnector>> macroConnectorAdder,
  ReportNode reportNode)
```
have been replaced with 
```
MacroConnectionsAdder(
  BlackBoxModelSupplier blackBoxModelSupplier,
  Consumer<MacroConnect> macroConnectAdder,
  BiConsumer<String, Function<String, MacroConnector>> macroConnectorAdder,
  ReportNode reportNode)
```

## `LoadWithTransformers` renaming
`LoadWithTransformers` renamed `LoadWithTransformersModel`