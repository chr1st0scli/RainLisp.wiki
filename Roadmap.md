# Future Ideas

- Add extension methods on EvaluationResult to make RainLisp easier to be consumed by other .NET systems.
- Add another parse-number flavor, so that it accepts a locale name. Example call: `(parse-number "2345,6789" "el-GR")`
- Add ceiling and floor to complement the `round` primitive.
- Provide a way to include other source files.
- Add a delay special form to support delayed evaluations. Delayed versions of list operations can then be built based on it.
- Add eval-string to complement the `eval` primitive. It will evaluate a string as code, whereas the latter evaluates quote symbols as code.
- Add a csharpscript primitive that is capable of evaluating C# code.
- Add primitives that allow the interoperability with .NET libraries via reflection.