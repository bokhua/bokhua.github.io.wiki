## Description
There are different ways to manage dependency injections including factory mode, constructor mode. Here I include one different approach, which uses C# class attribute feature. All you need to do is to inherit _**DependencyModel**_ and add custom attribute _**Depedency**_
```CSharp
public class TestClass : DependencyModel
{
    [Dependency(typeof(FileLogger))]

    public ILogger MyLogger1 { get; set; }

    [Dependency(typeof(DBLogger))]

    public ILogger MyLogger2 { get; set; }
}
```
in your class, then it will auto inject _**FileLogger**_ as _**ILogger**_ implementation. Check the detailed source code below.

## Create custom attribute dependency class and base dependency model for auto injection
**Depedency.cs**
```CSharp
using System;

namespace Test
{
    public class Dependency : Attribute
    {
        public Type DependentType { get; set; }

        public Dependency()
        {
        }

        public Dependency(Type classType)
        {
        }
    }
}

```

**DepedencyModel.cs**
```CSharp
using System;
using System.Linq;

namespace Test
{
    public class DependencyModel
    {
        public void OnBind()
        {
            this.BindProperties();
        }

        private void BindProperties()
        {
            foreach (var property in this.GetType().GetProperties())
            {
                foreach (var attribute in property.CustomAttributes)
                {
                    if (attribute.AttributeType == typeof(Dependency) && property.GetValue(this) == null)
                    {
                        object dependentType;

                        if (attribute.ConstructorArguments.Count > 0)
                        {
                            dependentType = attribute.ConstructorArguments[0].Value;
                        }
                        else
                        {
                            dependentType = attribute.NamedArguments.FirstOrDefault(x => x.MemberName == "DependentType").TypedValue.Value;
                        }

                        var dependentObject = Activator.CreateInstance((Type)dependentType);

                        property.SetValue(this, dependentObject);
                    }
                }
            }
        }
    }
}
```

## Create multiple logger implementations

**ILogger.cs**
```CSharp

namespace Test
{
    public interface ILogger
    {
        void Log();
    }
}
```

**FileLogger.cs**
```CSharp

namespace Test
{
    public class FileLogger : ILogger
    {
        public void Log()
        {
            Console.WriteLine("This is file logger.");
        }
    }
}
```

**DBLogger.cs**
```CSharp

namespace Test
{
    public class DBLogger : ILogger
    {
        public void Log()
        {
            Console.WriteLine("This is db logger.");
        }
    }
}
```

## A sample class to bind logger dependencies in two ways

**TestCase.cs**
```CSharp

namespace Test
{
    public class TestCase : DependencyModel // Inherit DependencyModel, to auto inject all properties' dependencyies
    {
        // Dependency injection using Dependency constructor param. I prefer this for less typing.
        [Dependency(typeof(DBLogger))]

        public ILogger Logger1 { get; set; }

        // Dependency injection using Dependency class member
        [Dependency(DependentType = typeof(FileLogger))]

        public ILogger Logger2 { get; set; }

        public TestCase()
        {
            // Call inject method when initiating class
            base.OnBind();
        }

        public void Run()
        {
            Logger1.Log();

            Logger2.Log();
        }
    }
}

```

## Finally main method

**Program.cs**
```CSharp
namespace Test
{
    class Program
    {
        static void Main(string[] args)
        {
            new TestCase().Run();
        }
    }
}
```