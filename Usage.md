## Training

To train a parser, you need:

  * A dependency treebank in CoNLL-X format.
  * A feature specification file ([basic example](https://github.com/danieldk/dpar/blob/pproj/example/example.features), [example using morphology](https://github.com/danieldk/dpar/blob/pproj/example/clarin-2015.features))
  * A parser configuration file ([example](https://github.com/danieldk/dpar/blob/pproj/example/parser.conf))

You can then train the parser using `dpar-train`:

~~~
dpar-train parser.conf train-treebank.conll
~~~

Training will create a features file and a model (with the filenames specified in the parser configuration).

## Evaluation

The parser can be evaluated using `dpar-evaluate`:

~~~
dpar-evaluate parser.conf eval-treebank.conll
~~~

## Parsing

The `dpar-parse` command can be used to parse new data. The input should be in CoNLL-X format, containing
the columns used in the feature specification. The output is also in CoNLL-X format:

~~~
dpar-evaluate parser.conf unparsed.conll > parsed.conll
~~~