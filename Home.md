# Immutable relations for .NET

NuGet link: [https://www.nuget.org/packages/ImmutableRelations](https://www.nuget.org/packages/ImmutableRelations) 

This repository provides a C# implementation for immutable, n-ary relations. ... So what does this mean?
* **Relation** is meant in the mathematical/computational/[database](https://en.wikipedia.org/wiki/Relation_(database)) sense: A set of tuples.
* **n-ary** means that the data structure can principally be used to manage relations of any arity. The most common use are surely binary relations. However, you it also useful for unary relations - in which case the data structure degenerates simply to (hash) set. Ternary relations are supported as well. Relations of higher arity can be supported by implementing a custom version of the `ITupleAdapter<TupleType>` interface.
* *Immutable* means that each modification of the data structure returns a new instance of it, keeping the original data structure unmodified. You may already know this principle from functional programming or `System.Collections.Immutable` (part of [.NET Core](https://github.com/dotnet/corefx/tree/master/src/System.Collections.Immutable) and available on [NuGet.org](https://github.com/dotnet/corefx/tree/master/src/System.Collections.Immutable)).