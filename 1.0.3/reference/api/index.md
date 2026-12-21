# markdown\_pycon

Markdown PyCon package.

Markdown extension to parse `pycon` code blocks without indentation or fences.

Classes:

- **`Highlighter`** –

  Code highlighter that tries to match the Markdown configuration.
- **`PyConBlockProcessor`** –

  Our block processor.
- **`PyConExtension`** –

  Our Markdown extension.

Functions:

- **`makeExtension`** –

  Return extension.

## Highlighter

```
Highlighter(md: Markdown)
```

Bases: `Highlight`

Code highlighter that tries to match the Markdown configuration.

Picking up the global config and defaults works only if you use the `codehilite` or `pymdownx.highlight` (recommended) Markdown extension.

- If you use `pymdownx.highlight`, highlighting settings are picked up from it, and the default CSS class is `.highlight`. This also means the default of `guess_lang: false`.
- Otherwise, if you use the `codehilite` extension, settings are picked up from it, and the default CSS class is `.codehilite`. Also consider setting `guess_lang: false`.
- If neither are added to `markdown_extensions`, highlighting is enabled anyway. This is for backwards compatibility. If you really want to disable highlighting even in *mkdocstrings*, add one of these extensions anyway and set `use_pygments: false`.

The underlying implementation is `pymdownx.highlight` regardless.

Parameters:

- ### **`md`**

  (`Markdown`) –

  The Markdown instance to read configs from.

Methods:

- **`highlight`** –

  Highlight a code-snippet.

### highlight

```
highlight(
    src: str,
    language: str | None = None,
    *,
    dedent: bool = True,
    linenums: bool | None = None,
    **kwargs: Any,
) -> str
```

Highlight a code-snippet.

Parameters:

- #### **`src`**

  (`str`) –

  The code to highlight.
- #### **`language`**

  (`str | None`, default: `None` ) –

  Explicitly tell what language to use for highlighting.
- #### **`dedent`**

  (`bool`, default: `True` ) –

  Whether to dedent the code before highlighting it or not.
- #### **`linenums`**

  (`bool | None`, default: `None` ) –

  Whether to add line numbers in the result.
- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Pass on to `pymdownx.highlight.Highlight.highlight`.

Returns:

- `str` –

  The highlighted code as HTML text, marked safe (not escaped for HTML).

## PyConBlockProcessor

Bases: `BlockProcessor`

Our block processor.

Methods:

- **`run`** –

  Handle the block. Highlight as `pycon` code block.
- **`test`** –

  Test whether we should process this block.

### run

```
run(parent: Element, blocks: list[str]) -> bool | None
```

Handle the block. Highlight as `pycon` code block.

### test

```
test(parent: Element, block: str) -> bool
```

Test whether we should process this block.

## PyConExtension

Bases: `Extension`

Our Markdown extension.

Methods:

- **`extendMarkdown`** –

  Register the block processor.

### extendMarkdown

```
extendMarkdown(md: Markdown) -> None
```

Register the block processor.

Add an instance of our [`PyConBlockProcessor`](<https://pawamoy.github.io/markdown-pycon/1.0.3/reference/api/index.md#markdown_pycon.PyConBlockProcessor> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">PyConBlockProcessor</span>") to the Markdown parser.

Parameters:

- #### **`md`**

  (`Markdown`) –

  A Markdown instance.

## makeExtension

```
makeExtension(*args: Any, **kwargs: Any) -> PyConExtension
```

Return extension.
