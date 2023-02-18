# Page Specification

## The following objects can be pages:

- A plaintext file (.md, no prefix, etc.)
  - IndentationMarkdown (IMD) header
  - `#`-style header
- A directory
- A Python file
  - A Python class
  - A Python function
  - A Python variable that can be `str`-ified
- A Python module

## Self-name entrypoint:

If a page contains a subpage with the same name, the subpage acts as the entrypoint for the page.
This is true recursively.

If the page doesn't have an entrypoint, all of its subpages are merged and displayed.

## Page content is automatically parsed as IMD
Unless:
- Specified otherwise
- Detected `# Headers`

Even `myvar = "hello  # hi"`

## Pages can have:
- Aliases
- Related pages (point out on one side and shows up on both)
- Tags
- \_underscore means don't render unless explicitly requested

## Pages that must have a subpage:
- Directories
- Python modules

## Page evaluations without subpages:
- Plaintext files: read from disk
- Python files and functions: nameless strings

## Running the Python object to render it:
- Modules are imported
  - Not sure about treating `__init__.py` as full blown entrypoints, or just as a conventional way to bubble up the module's subpages.
- Functions are called
- Classes are instantiated
- Variables are rendered as strings