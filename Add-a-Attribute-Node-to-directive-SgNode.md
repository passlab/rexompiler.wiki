For `declare mapper` directive, we need to attach `mapper` to the directive SgNode instead of clause. So far, there's only `critical` directive that has a similar situation. `critical` has `SgName` as its attribute while all the other directives have no such extra parameter.
https://github.com/passlab/rexompiler/blob/3cab28d95739f272ce2a6ce16d61b9193e22966f/src/ROSETTA/src/statement.C#L4245-L4246

Based on the same logic, we can add new attributes for a directive.
```c
OmpDeclareMapperStatement.setDataPrototype ( "SgExpression*", "mapper", "= NULL",
              NO_CONSTRUCTOR_PARAMETER, BUILD_ACCESS_FUNCTIONS, NO_TRAVERSAL, NO_DELETE);

OmpDeclareMapperStatement.setDataPrototype ( "bool", "useDefault", "= false",
              CONSTRUCTOR_PARAMETER, BUILD_ACCESS_FUNCTIONS, NO_TRAVERSAL, NO_DELETE);
```

In this example, we add a variable `mapper` in `SgExpression*` type to the node of `declare mapper`.

1. `NO_CONSTRUCTOR_PARAMETER` means `mapper` doesn't perform as a parameter for the constructor of `declare mapper`.
For comparison, the next attribute `useDefault` is set to `CONSTRUCTOR_PARAMETER`. Therefore, we have to provide a bool value while creating a new instance of `OmpDeclareMapperStatement`.

1. `BUILD_ACCESS_FUNCTIONS` means the getter and setter functions will be generated automatically. We can use `get_mappper()` and `set_mapper(SgExpression*)` to access `mapper` in the `declare mapper` instance.

1. `NO_TRAVERSAL` indicates that this new attribute won't be traversed. It's important because in `REX` compiler a directive node isn't allowed to have a child node with the setting `DEF_TRAVERSAL`. In that case, the compilation will lead to some errors.

1. `NO_DELETE` hasn't been explored. We can leave it as is for now.
