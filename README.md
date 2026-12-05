# ts-morse-code-translator

Encode and decode International Morse Code with explicit dot-dash sequences and separators.

```js
import { encode, decode } from 'ts-morse-code-translator';

encode('SOS');
// '... --- ...'

decode('.... . .-.. .-.. --- / .-- --- .-. .-.. -..');
// 'HELLO WORLD'
```

The package is ESM-only and has no dependencies.

## Why this exists

Most Morse snippets online either concatenate everything without separators, or
invent a private convention for word breaks. This library fixes one convention:
a single space between letters and ` / ` between words. That makes the output
unambiguous and round-trippable, at the cost of being slightly more verbose than
Morse written by hand.

## The awkward edge

Characters outside the International Morse alphabet throw a `MorseError` instead
of being skipped. For example, `encode('HELLOé')` fails rather than quietly
dropping the `é`. Silent loss is harder to notice than an exception, and a
translator that changes its input without saying so is a bug factory.

## API

### `encode(text)`

Returns the Morse representation of `text`. Input is uppercased, so `'sos'` and
`'SOS'` produce the same result. Whitespace runs collapse to a single word break.
Throws `MorseError` for non-string input or unsupported characters.

### `decode(morse)`

Returns uppercase plain text. Tokens are dot-dash sequences; a lone `/` token is
a word boundary. Extra whitespace is ignored. Throws `MorseError` for non-string
input or unknown tokens.

### `MorseError`

Subclass of `Error` thrown by both functions. `name` is `'MorseError'`.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

