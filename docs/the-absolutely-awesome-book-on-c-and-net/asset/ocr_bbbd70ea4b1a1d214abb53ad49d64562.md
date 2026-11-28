```
InternalDbSet<TEntity>>)
{
    throw new ArgumentException("Invalid query");
}

var queryCompiler = (IQueryCompiler)QueryCompilerField.
    GetValue(query.Provider);
var nodeTypeProvider = (INodeTypeProvider)NodeTypeProviderField.
    GetValue(queryCompiler);
var parser = (IQueryParser)CreateQueryParserMethod.
    Invoke(queryCompiler, new object[] { nodeTypeProvider });
var queryModel = parser.GetParsedQuery(query.Expression);
var database = DatabaseDependencies.GetValue(queryCompiler);
var queryCompilationContextFactory = (DatabaseDependencies)
    DatabaseDependenciesField.GetValue(database).
    QueryCompilationContextFactory;
var queryCompilationContext = queryCompilationContextFactory.
    Create(false);
var modelVisitor = (RelationalQueryModelVisitor)
    queryCompilationContext.CreateQueryModelVisitor();
modelVisitor.CreateQueryExecutor<TEntity>(queryModel);
var sql = modelVisitor.Queries.First().ToString();

return sql;
}
}
```

The code above worked flawlessly with the version 2.0.0 of EF Core. However, it didn't work anymore with the next minor release, i.e. version 2.1.0.

That's the danger of using reflection in such a way.

Because the code is accessing internal members, there's no guarantee that these won't change in a future version. Private members are usually private for a reason. They give developers the freedom to refactor the code without having to keep them intact as they should with public members.

Because private members are accessed with the help of literal strings passed to the reflection APIs, the compiler also can't verify whether these members are still there. The code above will compile just fine even with the latest version of EF Core. It will