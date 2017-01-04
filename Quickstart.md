## For .NET Core Console Application

 1. Add the **OmniXaml.Services** package to it
 2. Insert this code:

```<language>
using System;
using System.Collections.Generic;
using System.Reflection;
using OmniXaml.Attributes;
using OmniXaml.Services;

[assembly: XmlnsDefinition("root", "Sample")]

namespace Sample
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<Assembly> assemblies = new List<Assembly> { Assembly.GetEntryAssembly() };
            var constructionResult = new XamlLoader(assemblies).Load(@"<MyObject xmlns=""root"" Property=""Hello!"" />");
            var instance = constructionResult.Instance;

            Console.WriteLine(instance);
        }
    }

    public class MyObject
    {
        public override string ToString()
        {
            return $"Hola, soy un {GetType().Name} y mi propiedad dice: {Property}";
        }

        public string Property { get; set; }
    }
}
```
 3. Run it.

What are we doing here? 

 - First, we are create a list of assemblies in which our model is defined (we will call this list **Reference Assemblies**). In our sample, the Reference Assemblies will be a list with only one element: our Entry Assembly, that is the assembly that contains our model.
 - We create a `XamlLoader` and with our `Reference Assemblies` 
 - In the very same line, we invoke the Load method with the XAML we want to load. Notice that this XAML is very simple:
 
	```<MyObject xmlns="root" Property="Hello!" />``` 
 - 