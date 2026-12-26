# Stripping annotations
# @weight 1

doc-strip writes a PDF without the annotations of the subtypes it is
given.  annotated.pdf has two pages: a highlight and a sticky note with a
pop-up each and a link, then a highlight and an underline.

## what is taken off

### the highlights, the notes or both, each with its pop-up; the link and the underline stay

```doc
(import x/codec/pdf)
(def kinds
  (fn (_ file)
    (def f (Pdf open (first file) (List ref 2 file)))
    (List map
      (fn (_ page)
        (List flat-map
          (fn (_ a) ((fn (_ s) (match ((null? s) ()) (#t (list (first (rest s)))))) (Pdf lookup f a "Subtype")))
          (rest (Pdf lookup f page "Annots"))))
      (Pdf pages f))))
(def annotated "tests/fixtures/annotated.pdf")
(write (List map
  (fn (_ subtypes)
    (def made (doc-strip annotated subtypes))
    (list (kinds (first made)) (rest made)))
  (list () (list "Highlight") (list "Text") (list "Highlight" "Text"))))
```
---
    (((("Highlight" "Popup" "Text" "Popup" "Link") ("Highlight" "Underline")) (0 0)) ((("Text" "Popup" "Link") ("Underline")) (2 0)) ((("Highlight" "Popup" "Link") ("Highlight" "Underline")) (1 0)) ((("Link") ("Underline")) (3 0)))

### the file's own bytes come first, unchanged; with nothing to strip they are all of it

```doc
(def was (File read-all "tests/fixtures/annotated.pdf"))
(def size (str-byte-len was))
(def both (first (doc-strip "tests/fixtures/annotated.pdf" (list "Highlight" "Text"))))
(def none (first (doc-strip "tests/fixtures/hello.pdf" (list "Highlight" "Text"))))
(write (list (str=? was (Str8 sub 0 size (first both))) (< size (List ref 2 both))
             (= (List ref 2 none) (rest (Assoc find (lit size) (File stat "tests/fixtures/hello.pdf"))))))
```
---
    (#t #t #t)

## the command line

### the output is named after the file, or given; each option takes off its own

```doc
(File copy "tests/fixtures/annotated.pdf" "tests/lib/strip.pdf")
(def left (fn (_ path) (List map (fn (_ s) (List ref 1 (doc-strip path (list s)))) (list "Highlight" "Text"))))
(def statuses
  (list (doc-main (list "--strip-annotations" "tests/lib/strip.pdf"))
        (doc-main (list "--strip-highlights" "tests/lib/strip.pdf" "tests/lib/strip-h.pdf"))
        (doc-main (list "--strip-notes" "tests/lib/strip.pdf" "tests/lib/strip-n.pdf"))
        (doc-main (list "--strip-highlights" "--strip-notes" "tests/lib/strip.pdf" "tests/lib/strip-hn.pdf"))))
(newline)
(write (list statuses (List map left (list "tests/lib/strip.pdf" "tests/lib/strip-clean.pdf" "tests/lib/strip-h.pdf" "tests/lib/strip-n.pdf" "tests/lib/strip-hn.pdf"))))
```
---
    ((0 0 0 0) ((2 1) (0 0) (0 1) (2 0) (0 0)))

### an annotation written into its page is left and said, with status 1; the rest are taken off

```doc
(def status (doc-main (list "--strip-highlights" "tests/fixtures/annotated-direct.pdf" "tests/lib/strip-direct.pdf")))
(newline)
(write (list status (rest (doc-strip "tests/fixtures/annotated-direct.pdf" (list "Highlight")))
             (rest (doc-strip "tests/lib/strip-direct.pdf" (list "Highlight")))))
```
---
    (1 (1 1) (0 1))

### 2 for another format read or written, or --edit or --info beside it; 1 for a file that is no PDF

```doc
(def p "tests/fixtures/annotated.pdf")
(write (list (doc-main (list "--strip-notes" p "tests/lib/strip.md"))
             (doc-main (list "--strip-notes" "-t" "html" p))
             (doc-main (list "--strip-notes" "-f" "text" p))
             (doc-main (list "--strip-notes" "-e" p))
             (doc-main (list "--strip-notes" "-i" p))
             (doc-main (list "--strip-notes" "tests/fixtures/notes.md" "tests/lib/strip-no.pdf"))
             (File exists? "tests/lib/strip-no.pdf")))
```
---
    (2 2 2 2 2 1 #f)
