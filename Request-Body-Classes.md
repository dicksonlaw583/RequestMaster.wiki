## Request Body Classes

These classes are meant to be used with the `body` parameter in [request-sending functions](Sending-Requests).

### StructBody(data)

An `application/json` request body encoded using [`json_stringify`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FFile_Handling%2FEncoding_And_Hashing%2Fjson_stringify.htm).

#### Fields

- `data`: The data struct associated with this request body.

#### Methods

- `addValue(k, v)`: Add a new key-value pair to this request body.
- `getBody()`: Return the request body as a string.

#### Example

```gml
new StructBody({
    name: "Alice Anderson",
    email: "alice.anderson@example.com",
})
```

### XwfuBody(data)

An `application/x-www-form-urlencoded` request body.

#### Fields

- `data`: The data struct associated with this request body.

#### Methods

- `addValue(k, v)`: Add a new key-value pair to this request body.
- `getBody()`: Return the request body as a string.

#### Example

```gml
new XwfuBody({
    name: "Alice Anderson",
    email: "alice.anderson@example.com",
})
```

### MultipartBody(data)

A `multipart/form-data` request body. **Only with this body type can you attach files as [multipart file parts](Multipart-Data-Utilities#file-part-classes) in a key-value pair.**

#### Fields

- `data`: The data struct associated with this request body.

#### Methods

- `addValue(k, v)`: Add a new key-value pair to this request body.
- `getBody()`: Return the request body as a buffer.
- `cleanBody()`: Free the memory associated with the generated body buffer.

#### Example

```gml
new MultipartBody({
    name: "Alice Anderson",
    email: "alice.anderson@example.com",
    avatar: new FilePart("avatar.png"),
})
```

### JsonBody(data)

An `application/json` request body encoded using the [JSON Structs library](https://github.com/dicksonlaw583/JsonStruct).

**IMPORTANT: Please use `StructBody` instead if you are not using the JSON Structs library.**

#### Fields

- `data`: The data struct associated with this request body.

#### Methods

- `addValue(k, v)`: Add a new key-value pair to this request body.
- `getBody()`: Return the request body as a string.

#### Example

```gml
new JsonBody({
    name: "Alice Anderson",
    email: "alice.anderson@example.com",
})
```
