# Template Parameters #
```d
template TP!(TemplateParameters) {...} // general form
template TP!T {...}      // can omit brackets for one type argument
func f!(T value)(T v2); // `!` helps make it clear `f` is a template function
```
## Template Alias Parameters #

A template alias parameter can take any type or value, _including_ 
built-in types:
```d
template TP!(alias A) {...}
int v;
```
`TP!int`, `TP!Object`, `TP!5`, `TP!v` are all acceptable instantiations.

## Template Variadic Parameters #

Passing multiple types:
```d
template TP!(Ts...) {...}
```
`TP!5` is _not_ a legal instantiation as `5` is not a type. To pass non-types as well, 
use a variadic alias parameter:
```d
template TP!(alias As...) {...}
```
Can be instantiated with `TP!(5, int)`.


