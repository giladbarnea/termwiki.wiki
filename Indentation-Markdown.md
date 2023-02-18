# Spec

- Automatic h1-h6 headings based on indentation
- Headings are pages
- `rich` tags: `[b]`, `[bright_red]`, etc.
- Include content inline: `[[page.sub.page]]`
- `# comments`
- Line breaks are rendered as-is

## Regular Markdown compatability:
- `# Headings` are not supported. They are replaced by indents.
- Indents for code blocks are not supported.


## Directives
```
text  # comment
text  # comment `with code`

:table (2+ spaces)
Header1  Header2
Row1     Row2
/:table

:image ./pic.png
:image ./pic.png 50x60
:see also: other_topic

:import
or actually [[name]] instead of :import?

>>>
❯ or $
```lang ... ```

:python ... /:python
![](...)
rich tags: [b] ... [/b]

multiline `...
blabla`
```

## Inferring header from body
```
This is obvious:
Title
  blabla

But this is tricky (should understand that Title is the header, and blabla is the body):
Title
# link.com
  blabla
```