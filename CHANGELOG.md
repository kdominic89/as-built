# Changelog

Every published version is listed here with its digest.
A digest names both architectures of a version at once, `linux/amd64` and
`linux/arm64`, and it is what a workflow should pin.

## 0.2.0

```text
ghcr.io/kdominic89/as-built-dotnet@sha256:88bbc7c38b970c9100a648435a6a383044885f0ea81ebef22d3cf98736e99ffd
```

- The image carries the .NET 11 runtime; 0.1.0 carried .NET 10.
  A tree that targets .NET 10 is read as before.
- Links are read as a renderer reads them, in Markdown and as the `href`
  or `src` of an HTML element; the README says what counts as a link and
  as an anchor.
  A link inside a code span, a code block or a comment is no longer held
  against the tree.
- A diagram inside a quote or a list item is read and written again.
- A run ends with exit code 2 where it could not read what it was told to:
  a decisions directory named with `--decisions`, or a source file the
  helper returned nothing for.
  0.1.0 took the first for empty and drew the tree without the second.
- `write` replaces the document in one step,
  and only where it still is what the run read.
- The files macOS keeps attributes in, `._<name>`, are passed over.
  0.1.0 read one beside a project file as a second project.
- The examples in the README name a version and write `${PWD}`:
  the image never had a `latest` tag,
  and zsh mounted `"$PWD:$PWD:ro"` somewhere else.

## 0.1.0

```text
ghcr.io/kdominic89/as-built-dotnet@sha256:67acbabae5a3d0d299c9697d82f4b5fe3108c3bc478a5f78c5e1bdf565759720
```

The first version.

- `check` says where the diagrams and tables the program owns in an
  architecture document and the code have come apart.
- `write` writes those diagrams and tables again from the code.
