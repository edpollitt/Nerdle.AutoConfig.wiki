AutoConfig is an automagical, convention-based, customisable, extensible library for mapping configuration files to POCO C# objects/interfaces with the absolute minimum of code. 

AutoConfig will handle nearly all requirements by convention out of the box, mapping simple types, strings, enums, nullables, enumerables, collections, lists, arrays, dictionarys, and arbitrarily complex nested types.

Additionally, AutoConfig is fully customisable without the use of Attributes, ensuring your configuration POCOs remain completely uncoupled from the mapping library.

## Installation
via NuGet
```csharp
Install-Package Nerdle.AutoConfig
```

##Simple usage

Define an interface or class for your configuration settings.
```csharp
public interface IExampleConfiguration
{
    string Foo { get; }
    DateTime Bar { get; }
    DayOfWeek Baz { get; }
}
```
Add a custom configuration section in app.config / web.config. The section and element names should match your configuration object in camelCase (this can be overridden if desired).
```xml
<configuration>

  <configSections>
    <section name="exampleConfiguration" 
             type="Nerdle.AutoConfig.Section, Nerdle.AutoConfig" />
  </configSections>

  <exampleConfiguration>
    <foo>hello</foo>
    <bar>21 July 1969</bar>
    <baz>Monday</baz>
  </exampleConfiguration>

</configuration>
```
AutoConfig can map your configuration to either a concrete class or an interface. When requesting an interface mapping, an interface implementation will be generated and emitted in to the assembly by the library at runtime. 

```csharp
[Test]
public void MappingTheExampleConfiguration()
{
    var exampleConfiguration = AutoConfig.Map<IExampleConguration>();

    exampleConfiguration.Should().BeAssignableTo<IExampleConfiguration>();

    exampleConfiguration.Foo.Should().Be("hello");
    exampleConfiguration.Bar.Should().Be(new DateTime(1969, 7, 21));
    exampleConfiguration.Baz.Should().Be(DayOfWeek.Monday);
}
```
