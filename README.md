# x-doc

<p align="center"><img src="docs/bitwise-banner.svg" alt="x-doc, with Bitwise the owl" width="100%"></p>

Documents shown, described and converted, written in
[x-lang](https://github.com/jonruttan/x-lang) and loaded as a lang.  It
reads Markdown, HTML, PDF and plain text, and writes each of them.

    x -l doc -- FILE
    x -l doc -- -i FILE
    x -l doc -- FILE OUTPUT
    x -l doc -- -t FORMAT FILE [OUTPUT]
    x -l doc -- -e FILE [OUTPUT]
    x -l doc -- --strip-annotations FILE [OUTPUT]
    x -l doc -- -l | -V | -h

## Showing

With a file and nothing else, the document is laid out as text: headings,
paragraphs wrapped, lists marked, quotes barred and code kept as written,
as wide as the terminal, or 80 columns when the output is not one.
`-w N`, `--width N`, sets the columns.

    x -l doc -- notes.md
    x -l doc -- paper.pdf | less

## Describing

`-i`, `--info`, prints what the document is, a line a fact: the file, its
format, its title, a PDF's pages, and how many headings and words it
holds.  The title is the format's own, an HTML page's `<title>` or a PDF's
`/Title`, and the first heading's text when it has none.

    x -l doc -- -i paper.pdf

## Converting

With an output file, the document is written in the format the output's
name ends with.  `-t FORMAT`, `--to FORMAT`, names the format instead,
and with no output file the document goes to standard output.

    x -l doc -- paper.pdf paper.md
    x -l doc -- notes.md notes.pdf
    x -l doc -- -t html notes.md > notes.html

## Editing

`-e`, `--edit`, opens the document in an editor as Markdown and writes
what the editor leaves in the document's own format: over the file, or
to an output file when one is given, in that file's format.  The editor
is `$VISUAL`, else `$EDITOR`, else `vi`.

    x -l doc -- -e paper.pdf
    x -l doc -- -e page.html notes.md

Nothing is written when the text is left as it was or the editor ends
with an error.  A Markdown or a text file edited in place is given to
the editor as it is.

A file edited in place is written again whole, by the format's writer:
a PDF keeps its text, its headings and its lists, and loses its layout,
its fonts and whatever the reader does not read.  An output file leaves
the first as it was.

## Stripping annotations

A reader's highlights and sticky notes are annotations, laid over a PDF's
pages.  These write the PDF without them:

| Option | Takes off |
|---|---|
| `--strip-highlights` | The highlights |
| `--strip-notes` | The sticky notes |
| `--strip-annotations` | Both |

    x -l doc -- --strip-annotations book.pdf
    x -l doc -- --strip-highlights book.pdf plain.pdf

With no output file, `book.pdf` is written as `book-clean.pdf` beside it,
over a file already there.  Standard input's goes to standard output.
The pop-up of each annotation goes with it.  Links, form fields and every
other kind of annotation, an underline or a drawing among them, stay.

The pages keep their layout: the file's own bytes are written as they are,
with an update after them that empties the annotations.  What they held is
still in the file's bytes, so this does not remove anything private.

An annotation written into a page itself, not as an object of its own,
cannot be taken off this way.  The rest are, the file is written, and how
many were left is said with exit status 1.

## Formats

| Format | Endings | Read as | Written as |
|---|---|---|---|
| `markdown` | `.md` `.markdown` `.mdown` | CommonMark | CommonMark |
| `html` | `.html` `.htm` | Its headings, paragraphs, lists, quotes, code, links and tables | A page under the document's title |
| `pdf` | `.pdf` | Its headings, paragraphs, lists, quotes, code, links, tables and pictures, bold and italic kept | US Letter pages in Helvetica and Courier, with pictures |
| `text` | `.txt` `.text` | One block that keeps its lines | The document laid out in columns |

`-l`, `--list`, prints the formats.  A file's format is its name's ending;
a file that begins with a PDF's signature is a PDF whatever its name, and
a file no format claims is read as text.  `-f FORMAT`, `--from FORMAT`,
reads the file as that format whatever its name.

A document written as a PDF holds its images as pictures, read from the
files they name: a destination is a path from the folder the document is
in, or from here for standard input, and a JPEG, PNG or GIF there is the
picture.  An image a URL names, or whose file is not there, is its
alternative text.  A PDF's picture read back is an image with its file,
title and alternative text.

The formats are x-lang's: `x/codec/document` names them and reads and
writes them, and a format added there is one this command has.

## Standard input

The file `-` is standard input, read to its end.  It is text unless it is
a PDF or `--from` names its format.

    curl -s https://example.com/ | x -l doc -- -f html -t markdown -

## Exit status

0 when the document was shown or written, 1 when the file could not be
read or the output written, or an annotation could not be stripped, 2 for a command line refused.

## Install

    make install

copies the bundle to `<share>/bundles/doc`, where `x -l doc` finds it.
`make check` runs the spec suite.

## License

MIT No Attribution (MIT-0).
