Each row in the table below represents a “developer need“ which has been expressed through one or more issues in this repository. For each need, we record precedents addressing this need, and the way that the Function Helpers proposals *currently* addresses the need. Having the needs listed here is just a way to organize information for the facilitation of clear and informed communication.

The addition of a “need“ to the table does not necessarily mean that addressing it (better or more directly) is within the scope of this proposal. If a need has currently been deemed *out of scope* of the proposal, we will use ~strike through~ to indicate it.

<table>
<thead>
<tr>
<th>Developer Need</th>
<th>Proposed Solution</th>
<th>Precedents</th>
</tr>
</thead>
<tbody>

<tr>
<td>To apply a series of unary functions to a value in left-to-right order</td>
<td>

```js
Function.pipe(value, ...fns)
```

</td>
<td>

- [`pipe` in fp-ts](https://gcanti.github.io/fp-ts/modules/function.ts.html#pipe)
- [`|>` in F#](https://docs.microsoft.com/en-us/dotnet/fsharp/language-reference/functions/#function-composition-and-pipelining)
- [`|>` in Elixir](https://hexdocs.pm/elixir/Kernel.html#%7C%3E/2)
- [`|>` in Elm](https://package.elm-lang.org/packages/elm/core/latest/Basics#(|%3E))
- [`|>` in Julia](https://docs.julialang.org/en/v1/base/base/#Base.:%7C%3E)
- [`|>` in LiveScript](https://livescript.net/#piping)
- [`Data.Function.&` in Haskell](https://hackage.haskell.org/package/base-4.15.0.0/docs/Data-Function.html#v:-38-)

</td>
</tr>

<tr>
<td>To apply a series of unary async functions to a value in left-to-right order</td>
<td>

```js
Function.pipeAsync(value, ...fns)
```

</td>
<td>
</td>
</tr>

<tr>
<td>To define a function in terms of a series of function calls in left-to-right order</td>
<td>

```js
Function.flow(...fns)
```

</td>
<td>

- [`flow` in Lodash](https://lodash.com/docs/4.17.15#flow)
- [`pipe` in Ramda](https://ramdajs.com/docs/#pipe)
- [`flow` in fp-ts](https://gcanti.github.io/fp-ts/modules/function.ts.html#flow)
- [`pipe(fns)` in Sanctuary](https://sanctuary.js.org/#pipe)

</td>
</tr>

<tr>
<td>To define a function in terms of a series of function calls in right-to-left order</td>
<td>

```js
Function.flow(...fns.reverse())
```

</td>
<td>

- [`compose` in Ramda](https://ramdajs.com/docs/#compose)
- [`flowRight` in Lodash](https://lodash.com/docs/4.17.15#flowRight)

</td>
</tr>

<tr>
<td>To define a function in terms of a series of async function calls in left-to-right order</td>
<td>

```js
x => Function.pipeAsync(x, ...fns)
```

</td>
<td>

- [`pipeP` in Ramda](https://ramdajs.com/docs/#pipeP)
- [`p-pipe` by sindresorhus](https://www.npmjs.com/package/p-pipe)

</td>
</tr>

<tr>
<td>To define a function in terms of a series of async function calls in right-to-left order</td>
<td>

```js
x => Function.pipeAsync(x, ...fns.reverse())
```

</td>
<td>

- [`composeP` in Ramda](https://ramdajs.com/docs/#composeP)

</td>
</tr>

<tr>
<td>

~To (partially) compose two unary functions in right-to-left order~ [[1]](https://github.com/js-choi/proposal-function-helpers/issues/5#issuecomment-933812250)

</td>
<td>

```js
Function.compose.bind(Function, f)(g)(x)
```

</td>
<td>

- [`compose` in Sanctuary](https://sanctuary.js.org/#compose)
- [`map` in Sanctuary](https://sanctuary.js.org/#map)
- [`map` in Ramda](https://ramdajs.com/docs/#map)
- [`B` from combinatory logic](https://gist.github.com/Avaq/1f0636ec5c8d6aed2e45)
- [`.` in Haskell](https://hackage.haskell.org/package/base-4.15.0.0/docs/Prelude.html#v:.)

</td>
</tr>

<tr>
<td>To create a function that always returns the same value</td>
<td>

```js
Function.constant(value)
```

</td>
<td>

- [`constant` in lodash](https://lodash.com/docs/4.17.15#constant)
- [`always` in Ramda](https://ramdajs.com/docs/#always)
- [`constant` in fp-ts](https://gcanti.github.io/fp-ts/modules/function.ts.html#constant)
- [`K` in Sanctuary](https://sanctuary.js.org/#K)
- [`constant-function` in stdlib](https://stdlib.io/docs/api/latest/@stdlib/utils/constant-function)
- [`K` from combinatory logic](https://gist.github.com/Avaq/1f0636ec5c8d6aed2e45)
- [`const` in Haskell](https://hackage.haskell.org/package/base-4.15.0.0/docs/Prelude.html#v:const)

</td>
</tr>

<tr>
<td>A function that returns its input unchanged to be used as an argument to HOFs</td>
<td>

```js
Function.identity
```

</td>
<td>

- [`identity` in lodash](https://lodash.com/docs/4.17.15#identity)
- [`identity` in Ramda](https://ramdajs.com/docs/#identity)
- [`identity` in fp-ts](https://gcanti.github.io/fp-ts/modules/function.ts.html#identity)
- [`I` in Sanctuary](https://sanctuary.js.org/#I)
- [`identity-function` in stdlib](https://stdlib.io/docs/api/latest/@stdlib/utils/identity-function)
- [`I` from combinatory logic](https://gist.github.com/Avaq/1f0636ec5c8d6aed2e45)
- [`id` in Haskell](https://hackage.haskell.org/package/base-4.15.0.0/docs/Prelude.html#v:id)

</td>
</tr>

<tr>
<td>A way to run side effects inside a functional pipeline</td>
<td>

```js
x => { sideEffect(x); return x; }
```

</td>
<td>

- [`tap` in Ramda](https://ramdajs.com/docs/#tap)
- [`tap` in lodash](https://lodash.com/docs/4.17.15#tap)
- [`inspect` in Rust](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.inspect)
- [`Debug.Trace` on Hackage](https://hackage.haskell.org/package/base-4.15.0.0/docs/Debug-Trace.html)

</td>
</tr>

</tbody>
</table>