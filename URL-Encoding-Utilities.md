## URL Encoding Utilities

- `xwfu_encode(thing)`: URL-encodes the given value. If the value is a:
	- String: Return its URL-encoded result.
	- Struct or `JsonStruct`: Return its [query string](https://en.wikipedia.org/wiki/Query_string) equivalent.
	- Any other type: Pass it through `string()` and return its URL-encoded result.
