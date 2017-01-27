# Non-generic parameter reader
The non-generic parameter reader is provided for scenarios in which an application does not know which parameters it expects to see at compilation time.
This can be the case for modular applications, where extension modules are able to register and receive additional parameters.

When using the non-generic reader, each parameter is assigned to an identifier.
Identifiers may be any `System.Object`, although these identifier objects must be suitable for storing in a hash table.
Thus, their `int GetHashCode()` and `bool Equals(object)` implementations must be suitable for distinguishing them apart.


## Creating a parser builder
Creating a non-generic parser builder is simple, just `new` one up:

```csharp
// using CSF.Cli.Parameters;
var builder = new ParameterParserBuilder();
```

## Registering your parameters
With a builder instance, the next step is to tell it about which parameters you expect to see on the command-line.
Each parameter is associated with an object identifier.
The identifier may be any `System.Object`, you may use strings, enumeration constants or any other object of your choice.
There are three methods on the builder, provided for registering parameters:

* `AddFlag`
* `AddValue`
* `RemainingArguments`

Please read the corresponding wiki page for an in-depth look at [[what flags & value parameters, as well as remaining arguments mean|Parameter types]].

For each of these three methods, the first parameter is the identifier value for that paramater.

For flags and value parameters, there are two optional parameters on the registration method which facilitate the specification of [[long and short parameter names|Parameter naming]].
Whilst both naming parameters are optional, *either at least one short name or at least one long name must be provided*.
These naming parameters may be used to provide a single name (the most common choice), or a collection of string names.

### AddFlag
The `AddFlag` method is used the following manner:

```csharp
builder.AddFlag(myIdentifier,
                shortName: "f",
                longName: "flag");
```

### AddValue
To declare a value parameter, use the `AddValue` registration method as follows:

```csharp
builder.AddValue(myIdentifier,
                 shortName: "v",
                 longName: "my-value",
                 optional: true);
```

The `optional` parameter is itself optional (defaulting to `true`).
If it is set to true, then it indicates that this is a value-optional command-line parameter.

When parsed, value parameters have the following behaviour:

* If the parameter is not present then the parameter is not recorded as present.
* If the parameter is present, has no associated value *and the parameter was registered as optional* then the parameter is recorded as present with a value equal to *an empty string*.
* If the parameter is present, has no associated value *and the parameter was not registered as optional* then the parameter is not recorded as present.
* If the parameter is present and has an associated value then the parameter is recorded as present with that value.

## Build the parser
Once all of your parameters are registered, you may build a parser/reader instance from the builder.
This is one line of code:

```csharp
var reader = builder.Build();
```

## Read parameters
Finally, the reader instance is used to read your parameters.
The arguments must be an `IList<string>` (a string array is fine).

```csharp
// 'args' is an IList<string>
var parsedParameters = reader.Parse(args);
```

## The parsed parameters
The output from a non-generic reader is an instance of `CSF.Cli.Parameters.ParsedParameters`.
This type has three methods of interest:

* `bool HasParameter(object)` - this indicates whether or not a parameter was present
* `string GetParameterValue(object)` - this gets the value for a value-type paramater
* `string[] GetRemainingArguments()` - this gets a collection of the remaining arguments