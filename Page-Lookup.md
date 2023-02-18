# Factors:

- Page name
- Page depth
- Input length


# Fuzziness

- Plural / singular
  - `foo` == `foos`
- Case
  - `foo` == `Foo` 
- Non-word characters
  - `foo` == `foo!`
- Typos
  - `fobar` == `foobar`
- File extensions
  - `foo` == `foo.md`


## Ambiguous cases (require user prompt):

## Multiple pages
### Input length != pages depth, pages have same name, same depth
```
Input: "array"

├── python
│    ├── array
│
├── bash
│    ├── array
```

### Input != pages names, pages have similar name, same depth
Both page names pass confidence threshold. If there was only one page, it would be rendered automatically.
```
Input: "array"

├── arry
├── aray
```

### Pages have same name because of fuzziness
Maybe require a special `*precise` flag so it only matches if the user types the exact name?
```
Input: "array"

├── array   *precise
├── arrays  *precise
```


## Non-ambiguous cases (don't require user prompt)

### The trivial case
```
Input: "python"

├── python
```


### Input length != page depth, but there's only 1 page with that name within that level:
Breadth-first search
```
Input: "array"

├── python
│    ├── array
```

### Input length != page depth, but there's only 1 page with that path:
100% path substring match AND only such match
```
Input: "python array"

├── OOP
│    ├── python
│    │    ├── array
├── bash
│    ├── array

```


## Probably error: 
```
Input: "array"

├── array.md
├── array.py
```

Also probably error:

```
Input: "array"

├── array.md
├── array/
│    ├── whatever.md
```
