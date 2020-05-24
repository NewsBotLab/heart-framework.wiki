# JSON

Heart-framework comes with a fully-fledged JSON parser that is also able to serialize/deserialize D types.

It can be used safely with exception-free error-handling which makes it suitable for production.

It fully supports UTF-8, UTF-16 and UTF-32.

UTF-8 is triggered when using **string**.
UTF-16 is triggered when using **wstring**.
UTF-32 is triggered when using **dstring**.

UTF-8 is the default and does not need to be passed as template argument.

**You cannot mismatch encodings, not even after the json has been parsed.**

Parsing/Serialization supports single-value types, array-types and associative-array types as well.

## Parsing a string to JSON (Unsafe)

```d
// UTF-8
auto json = parseJson!string(`{"key":"value"}`);

// UTF-16
auto json = parseJson!wstring(`{"key":"value"}`);
```

## Parsing a string to JSON (Safe)

```d
Json!string json;
string[] errorMessages;
if (parseJsonSafe(`{"key":"value"}`, json, errorMessages))
{
    // ...
}
else
{
    foreach (errorMessage; errorMessages)
    {
        // ...
    }
}
```

## JSON Object to string

```d
Json!string json;
...
auto jsonString = json.toString;
auto jsonPrettyString = json.toPrettyString;
```

*The examples below only show unsafe. To use safe versions just refer to the safe example above.*

*All of the functions have a safe equivalent that can be called using that same style.*

## Type Example (Used across all examples below.)

```d
final class Foo
{
    Bar bar;
    int boo;
    int[] n;
}

final class Bar
{
    public:
    string baz;
}

...

auto foo = new Foo;
foo.boo = 100;
foo.n = [1,2,3];
foo.bar = new Bar;
foo.bar.baz = "baz";
```

## Serialize Type To Json (Unsafe)

```d
auto json = serializeJsonObject(foo);
```

## Serialize Type To Json String (Unsafe)

```d
auto jsonString = serializeJson(foo);
auto jsonPrettyString = serializeJson(foo, true);

Output:
{"bar":{"baz":"baz"},"boo":100,"n":[1,2,3]}

{
        "bar": {
                "baz": "baz"
        },
        "boo": 100,
        "n": [
                1,
                2,
                3
        ]
}
```

## Deserialize Type From Json (Unsafe)

```d
auto foo = deserializeJsonObject!Foo(json);
```

## Deserialize Type From Json String (Unsafe)

```d
auto foo = deserializeJson!Foo(jsonString);
```