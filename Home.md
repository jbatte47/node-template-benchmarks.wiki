## Implementation Details

Templates are evaluated using [Benchmark.js][benchmark].

Consider the following benchmark code:

```js
suite.add('RegExp#test', function() {
  /o/.test('Hello World!');
});
```

The `add` function takes a label and a function to execute. Because of this, the `Trial` object has a name and a method. The `TrialFactory` creates sets of `Trial` objects in t-shirt sizes:

- `extraSmall` (1 record)
- `small` (10 records)
- `medium` (100 records)
- `large` (1,000 records)
- `extraLarge` (10,000 records)

[benchmark]: http://benchmarkjs.com/