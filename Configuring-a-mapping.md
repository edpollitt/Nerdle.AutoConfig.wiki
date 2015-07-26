```xml
AutoConfig.WhenMapping<IMyConfiguration>(
           mapping =>
                {
                    // override the default camelCasing
                    mapping.UseMatchingCase();
                    
                    // map property from config element/attribute named 'foofoo'
                    mapping.Map(x => x.Foo).From("foofoo");
                    
                    // mark property as optional, no exception will be thrown if
                    // the element/attribute is missing
                    mapping.Map(x => x.Bar).Optional();
                    
                    // specify a default value when the element/attribute is missing
                    mapping.Map(x => x.Baz).OptionalWithDefault("baz");

                    // register a custom mapper
                    mapping.Map(x => x.Qux).Using<MyCustomMapper>();
             
                    // register a custom mapper instance - use this overload if your 
                    // custom mapper doesn't implement a parameterless constructor
                    mapping.Map(x => x.Quux).Using(myCustomMapperInstance);
             
                    // it's a fluent interface, chain everything together
                    mapping.Map(x => x.Corge)
                           .From("wherever")
                           .Using<MyCustomMapper>()
                           .OptionalWithDefault(DateTime.Now);
                });
```

## Custom Mappers

A custom mapper can be specified by implementing the IMapper interface, where `Type` is the type being requested.
```c#
public interface IMapper
{
    object Map(XElement element, Type type);
}
```
For example, imagine we wanted to map values from comma delimited strings:

```xml
<configuration>
  <configSections>
    <section name="customMapperExample" type="Nerdle.AutoConfig.Section, Nerdle.AutoConfig" />
  </configSections>
  <customMapperExample>
    <foo>1,2,3,4,5</foo>
    <bar>one,two,three</bar>
    <baz>monday,tuesday</baz>
  </customMapperExample>
</configuration>
```

We could create a custom mapper such as

```c#
class CommaSeparatedListMapper : IMapper
{
    public object Map(XElement element, Type type)
    {
        var isEnumerable = type.IsGenericType &&
                type.GetGenericTypeDefinition() == typeof(IEnumerable<>);

        if (!isEnumerable)
            throw new InvalidOperationException("Expected an IEnumerable<> but got " + type);

        var enumerableType = type.GetGenericArguments().First();

        var converter = TypeDescriptor.GetConverter(enumerableType);

        if (converter.CanConvertFrom(typeof(string)))
        {
            var values = element.Value.Split(new[] { ',' }, StringSplitOptions.RemoveEmptyEntries)
                .Select(value => converter.ConvertFromString(value))
                .ToList();

            var list = Activator.CreateInstance(typeof(List<>).MakeGenericType(enumerableType));
            var listAdd = list.GetType().GetMethod("Add");

            values.ForEach(value => listAdd.Invoke(list, new[] { value }));

            return list;
        }
        throw new InvalidOperationException("Cannot convert string to type " + enumerableType);
    }
}
```

```c#
[Test]
        public void Using_a_custom_mapper()
        {
            AutoConfig.WhenMapping<ICustomMapperExample>(
                mapper =>
                {
                    mapper.Map(x => x.Foo).Using<CommaSeparatedListMapper>();
                    mapper.Map(x => x.Bar).Using<CommaSeparatedListMapper>();
                    mapper.Map(x => x.Baz).Using<CommaSeparatedListMapper>();
                });

            var config = AutoConfig.Map<ICustomMapperExample>();

            config.Foo.Should().Equal(1, 2, 3, 4, 5);
            config.Bar.Should().Equal("one", "two", "three");
            config.Baz.Should().Equal(DayOfWeek.Monday, DayOfWeek.Tuesday);
        }
```
