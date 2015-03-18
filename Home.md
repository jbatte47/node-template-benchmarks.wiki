## Implementation Details

Templates are evaluated using [Benchmark.js][benchmark].

Consider the following benchmark code:

```js
suite.add('RegExp#test', function() {
  /o/.test('Hello World!');
});
```

The `add` function takes a label and a function to execute. Because of this, the `Trial` object has a name and a method. The `TrialFactory` object creates sets of `Trial` objects in t-shirt sizes:

- `extraSmall` (1 record)
- `small` (10 records)
- `medium` (100 records)
- `large` (1,000 records)
- `extraLarge` (10,000 records)

Each "size" represents a `Trial` object that runs the specified engine with the indicated number of records to generate the resulting output data. For instance:

```js
var xs = factory.extraSmall();
suite.add(xs.name("mustache"), xs.method("mustache"))
  .add(xs.name("handlebars"), xs.method("handlebars"));
//etc
```

This is the equivalent of running:

```js
suite.add("TemplatingBenchmarks#mustache(XS)", function () {
  // execute 'mustache' test w/ 1 record
}).add("TemplatingBenchmarks#handlebars(XS)", function () {
  // execute 'handlebars' test w/ 1 record
});
```

Templating engines under evaluation:

- [Mustache][]
- [Handlebars][]
- [Dust][]
- [Hogan][]
- [Lodash][]
- [doT][]

Because the output type of each `Trial` run is a `CSV` string, one engine not driven by templates has been included to provide a domain-specific comparison point: [node-csv][]. Its results will be integrated into the rest so that seamless comparison is possible. This should serve as an interesting heuristic: **can a general-purpose template's performance hope to compete with a domain-specific generator**?

Unit tests are provided to ensure that CSV generation works as expected. This allows the benchmarking code to stay simple: no validation or output manipulation will take place. Only the compute cost of actually rendering the template output will be measured. This gives templating engines with a compile step an "unfair advantage". C'est la vie.

Results are made available on [the project homepage][home].

[benchmark]: http://benchmarkjs.com/
[doT]: http://olado.github.io/doT/index.html
[Dust]: http://www.dustjs.com/
[Handlebars]: http://handlebarsjs.com/
[Hogan]: http://twitter.github.io/hogan.js/
[home]: http://johnbatte.me/node-template-benchmarks
[Lodash]: https://lodash.com/docs#template
[Mustache]: https://mustache.github.io/
[node-csv]: https://github.com/wdavidw/node-csv