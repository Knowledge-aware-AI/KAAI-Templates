# KAAI thesis template

Edit the thesis details at the top of `main.tex`. Replace the sample text in
`parts/example.tex` with your own sections and add references to `references.bib`.
The title block includes the matriculation number and the names of the supervisor
and examiners.

Compile `main.tex` in Overleaf or run `latexmk -pdf main.tex` locally.

Add technical appendices as sections in `parts/appendices.tex`. They follow the
references and use the thesis's two-column layout. The
Selbstständigkeitserklärung comes last, on its own full-width page. If you have no
technical appendices, remove the sample section and the declaration will be
Appendix A.

For a signed scan, save the PDF as `signed-declaration.pdf` next to `main.tex`.
The template then includes the scan in place of the unsigned declaration.
Consult the [Faculty of Computer Science examination office](https://tu-dresden.de/ing/informatik/studium/examination-office/faqs)
for the signature and PDF format required for your degree program.

The template uses `acl.sty` and `acl_natbib.bst` from the official
[ACL LaTeX style files](https://github.com/acl-org/acl-style-files/tree/d5adc823ff0f80f98c80405ca0ab66c68e684409).
