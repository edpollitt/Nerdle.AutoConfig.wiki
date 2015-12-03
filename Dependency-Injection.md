AutoConfig does not cache generated config objects. When using a DI framework, the recommended pattern is to register your configuration interface to a constant (i.e. singleton) instance to avoid repeated parsing of the configuration file.

Example, using Ninject:

```csharp
Bind<IExampleConfiguration>().ToConstant(AutoConfig.Map<IExampleConfiguration>());
```

Or, referencing [Nerdle.AutoConfig.Ninject](https://www.nuget.org/packages/Nerdle.AutoConfig.Ninject)
```csharp
Bind<IExampleConfiguration>().ToConfig().InSingletonScope();
```