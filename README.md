# AsciiDoc [![Build + Test](https://github.com/vale-cli/AsciiDoc/actions/workflows/main.yml/badge.svg)](https://github.com/vale-cli/AsciiDoc/actions/workflows/main.yml) ![Vale version](https://img.shields.io/badge/vale-%3E%3D%20v3.31.0-blue.svg) ![license](https://img.shields.io/github/license/mashape/apistatus.svg)

> [!IMPORTANT]
> This package is deprecated. Its rules are now part of [Markup](https://github.com/vale-cli/Markup), which holds the markup rules for every format Vale reads. This repository gets no further changes.

The `AsciiDocLint` style is there with the same name, so a project switches by changing one line:

```ini
Packages = Markup

[*.{adoc,asciidoc}]
BasedOnStyles = AsciiDocLint
```

Markup rules for AsciiDoc as a [Vale](https://github.com/vale-cli/vale) style: the [Asciidoctor recommended practices](https://asciidoctor.org/docs/asciidoc-recommended-practices/), and the structural checks a page in any format is held to.

This style is for teams that already run Vale and want their markup rules in the same pass as their prose rules.

The style is named `AsciiDocLint`. It's written from the practices above, and it isn't a port of another linter.

## Getting Started

Add the package to your configuration file and run `vale sync`:

```ini
StylesPath = styles
MinAlertLevel = suggestion

Packages = AsciiDocLint

[*.{adoc,asciidoc}]
BasedOnStyles = AsciiDocLint
```

## Rules

### Recommended practices

| Rule | What it asks for | Default |
| ---- | ---------------- | ------- |
| `SentencePerLine` | One sentence on each line, and no sentence wrapped over two | on |
| `SectionTitleStyle` | `== Title`, not `== Title ==` | on |
| `NoSetextTitles` | No underlined titles | on |
| `DelimiterLength` | A block delimiter of four characters, no more | on |
| `DelimiterMatch` | A block closed by the delimiter that opens it, at the same length | on |
| `ListMarkerDepth` | As many asterisks as the item is deep; a dash only in a list that holds no other | on |
| `HeaderAttributes` | The document's attributes right under its title | on |
| `AttributePrefix` | `url-` or `uri-` on an attribute that holds a URL, `cnt-` on a counter | off |
| `AuthorLine` | An author line under the document's title | off |
| `UrlAttributes` | An attribute for a URL the page writes more than once | off |

The practices also ask that two lists side by side be split with `//-`. A rule can't tell two lists that have fused from one list, so there is none.

### Structure

| Rule | What it asks for |
| ---- | ---------------- |
| `HeadingIncrement` | No skipped section level |
| `SingleTitle` | One document title |
| `NoDuplicateHeading` | No two sections with one title under the same parent |
| `NoTrailingSpaces` | No space at the end of a line |
| `NoMultipleBlanks` | One blank line, not several |
| `NoHardTabs` | No tab outside a listing |
| `NoEmptyLinks` | A link that goes somewhere |
| `NoAltText` | Alternative text on every image |
| `SourceLanguage` | A language on every `[source]` block |
| `SingleTrailingNewline` | A newline at the end of the file |

## Options

A rule is switched on or off, or given a level, as any Vale rule is:

```ini
AsciiDocLint.AuthorLine = YES
AsciiDocLint.SentencePerLine = NO
AsciiDocLint.DelimiterMatch = warning
```

## Fixes

`SectionTitleStyle`, `DelimiterLength`, `ListMarkerDepth`, `HeaderAttributes`, `NoTrailingSpaces`, `NoMultipleBlanks`, and `SingleTrailingNewline` carry a fix:

```console
$ vale fix --apply docs
```

## Development

Each rule keeps its cases under `tests:`, and the module the delimiter rules share keeps its own in `lib/blocks.test.yml`. `./test.sh` runs them all with `vale test`.
