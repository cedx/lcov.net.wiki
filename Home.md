Parse and format [LCOV](https://github.com/linux-test-project/lcov) coverage reports,
in [C#](https://learn.microsoft.com/en-us/dotnet/csharp).
	
## Quick start
Install the latest version of **LCOV Reports for .NET** with [NuGet](https://www.nuget.org) package manager:

```shell
# At the root of your project folder...
dotnet add package Belin.Lcov
```

For detailed instructions, see the [installation guide](Installation).

## Usage
This library provides a set of classes representing a [LCOV](https://github.com/linux-test-project/lcov) coverage report and its data. 
The `Report` class, the main one, provides the parsing and formatting features.

- [Parse coverage data from a LCOV file](LCOV-parsing)
- [Format coverage data to the LCOV format](LCOV-formatting)
