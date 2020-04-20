## Welcome to the T_AngularJest

**FAQ**:
  1. Test failed when using "npm test" command. 
     * [Error] _SyntaxError: Cannot use import statement outside a module_
     * [Answer] In _package.json_ make sure that the value of "test" under "scripts" is "ng test"
```
            "scripts": {
                 ...
                 "test": "ng test",
                 ...
            },
            ...
```