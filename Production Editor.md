In general, the typesetting process involves:

1. Taking the author’s original documents, regardless of their format, and converting them into a Markdown manuscript.

2. Creating a metadata file that describes the authors, keywords, title, etc., in a way that will be readable by Pandoc.

3. Generating a publishable PDF version of the article, as well as a DOCX version that we submit to Michigan Press for conversion into XML.

## The Process

To typeset an article, follow (more or less) the following procedure:

1. **Create a repository for the paper.** Each paper will need a Github repository. We traditionally name these based on the author’s last name and the first word of the title, `LastName-FirstWord` (e.g., `Darwin-Origin`). Note that, of course, these should be **private** repositories.

   It is **very** important that the latest versions of **all** files be put into this repository, and that the repository be kept up to date. This will ensure that production could be handed off to someone else in the case of a personal emergency.

2. **Fetch final paper files.** The paper in question should be present in Janeway, in the “Typesetting Plugin” phase of the system. You should also have already been assigned as typesetter for the paper. This should allow you to see whatever the final files are that were accepted at the end of the process by the [[Executive Editor]] (whether DOCX, TeX, or something else, and possibly including figure files or other supplementary info).

   It’s of course possible that something might be missing at this stage. If that’s the case, let the [[Executive Editor]] know ASAP; it’s their responsibility to chase down those files at this stage.

3. **Convert the manuscript to Markdown.** In almost all cases – except, e.g., for LaTeX-submitted manuscripts with *lots* of complex mathematics – it is easier to convert the document to Markdown. This can be done with Pandoc. Run:

```sh
pandoc "Manuscript Final Revised Final.docx" -o author-submitted.md
```

   For LaTeX-format manuscripts, this is the time to take the `pandoc-template.tex` file that would normally be used by Pandoc and adapt the author’s own TeX file to that format. You can then do the following editing step in the TeX source.

4. **Edit the Markdown.** Perform a set of standard editing steps on the Markdown file that results.

   - Section headings should be simple Markdown headers (like `#` and `##`), without section numbers (as Pandoc/TeX will automatically number sections).
   - Figures, figure legends, and tables will almost certainly require some assorted and perhaps inventive editing.
   - The section before the references should be called “Literature cited”.
   - Other changes that are easily done via find-and-replace, like replacing hyphens with dashes between numbers.

   It's also important here to ensure that bibliographies conform to house style. See below.

5. **Build the metadata file.** There is a script in the `ptpbio-production` repository that can generate a basic version of the YAML file (called `metadata.yml`) that we need to provide all of the paper’s metadata. Run `ywr.sh` in the repository directory, follow the prompts, and then edit the file that results to make sure everything looks right.

   Note: this metadata file is only used for Markdown-format source documents; if you have a LaTeX-format manuscript, you can skip this step.
   
   Notes about some particular fields:
   
   - Dates (such as received, revised, and accepted) should be formatted like “8 November 2024.”

6. **Build a TeX version.** You should now be able to build a TeX version of the document by calling Pandoc, passing in the path to the `ptpbio-template` file in the `ptpbio-production` repository:

```sh
pandoc -f markdown -t latex author-submitted.md -o author-submitted.tex --wrap=none --standalone --metadata-file=metadata.yml --template=(path-to-ptpbio-template.tex)
```

7. **Make a proofs version.** Copy the initial TeX file to `proofs.tex`. Add the class option `proofs` to the `ptpb` document class (`\documentclass[proofs]{ptpbio}`). If you had any questions for the authors while editing, make sure to prepare them to be sent to the author.

8. **Send proofs for approval.** Send the proofs, along with any questions to the authors, for final approval.

9. **Finalize the document.** Create a “final” version of the Markdown and TeX documents, including the author’s changes, if any. Convert the Markdown document to DOCX:

```sh
pandoc -f markdown -t docx final.md -o final.docx --standalone --number-sections
```

   A few tweaks will usually need to be made to this DOCX file. Places where there are often issues include: (1) the footnote indicators for author affiliatons; (2) the list of keywords; (3) some extra text around the bibliography. Give it a quick check. This will be processed further by a contractor, so it does not need to be 100% perfect.

(FIXME: This needs manual verification that this produces decent/usable DOCX files; talk to Patrick about this.)

10. **Upload the results.** Go back to the page in Janeway in the Typesetting Plugin for this article. The PDF version should be uploaded in the “Current Galleys” section, by clicking on the “Upload New Typeset File” button. Make sure the “Label” for this file indicates something like “Typeset PDF Version.”

    The clean DOCX version, on the other hand, needs to be uploaded into the “Files for Typesetting” section. This is a bit more complicated. You’ll need to go to the “Logs, Documents and More” button at the top right of the article page, and click on “Document Management.” Then, on that page, click on the “Upload File” button at the bottom. Give it the label of “Final DOCX Version for XML” and upload the DOCX as a “Manuscript File.”

11. **Contact the Executive Editor.** When an issue is finally done and ready to be shipped to the press, the [[Executive Editor]] will take back over.

## House Bibliography Style

The PTPBio house bibliography style is *almost* Chicago author-date style, with a few tweaks:

- There is no “p.” or “pp.” in the parenthetical citations – directly use (Darwin 1859, 25–29).
- Do not use ampersands in parenthetical citations (Earl and Deem 2004).
- Do not use months in journal article bibliography entries.
- Do not use “Accessed” dates for anything that is not an online-only resource.
- Do not use a horizontal rule or a series of dashes for repeated author names. Fully duplicate the author name every time it’s used.
- Example bibliography entries:
  - Journal Article:
    
    Peck, Steven L. 2004. “Simulation as Experiment: A Philosophical Reassessment for Biological Modeling.” *Trends in Ecology and Evolution* 19 (10): 530–534.
  - Book:
    
    Sterelny, K., and P. E. Griffiths. 1999. *Sex and Death: An Introduction to Philosophy of Biology.* Chicago: University of Chicago Press.
  - Book Chapter:
    
    Mitchell, Sandra. 2009. “Complexity and Explanation in the Social Sciences.” *In Philosophy of the Social Sciences: Philosophical Theory and Scientific Practice,* edited by Chrysostomos Mantzavinos, 130–145. Cambridge: Cambridge University Press.
  - Online:
    
    Ereshefsky, Marc. 2016. “Species.” In *The Stanford Encyclopedia of Philosophy,* Summer 2016 Edition, edited by Edward N. Zalta. Accessed September 15, 2016. https://plato.stanford.edu/archives/sum2016/entries/species/.

A few other notes about “gotchas” in Chicago references:

- Only the first author name in the author list is inverted. The rest come in “First Last” order.
- There is *always* an Oxford comma in the list of authors, just before “and”, even if there are only two authors.
- In a parenthetical citation, references to things that are not page numbers should use “chap.”, “sec.”, or “fig.”, lowercase. In the text, “figure” should be spelled out and lowercase.
- The Chicago rules for printing number ranges are complex. If we just get close, that’s fine. But strictly speaking:
  - Under 100, use all digits.
  - If the first number is a multiple of 100, use all digits.
  - If the first number ends in 01 to 09, use only the changed part.
  - Otherwise, use two digits (or more, if needed).

### BibTeX

If the author provided their bibliography as a `.bbl` file, or if they directly pasted the `thebibliography` environment into their source TeX document, then you can adapt the classic LaTeX package `natbib` to produce our bibliography format with a few lines of code that are located in `snippets/natbib.tex` in the production repository.

### BibLaTeX

If you receive a `.bib` file and can regenerate the bibliography for the author, then there is a code snippet in the production repository (`snippets/biblatex.tex`) that can generate the house style using BibLaTeX (using `biblatex-chicago`). This is also available in the template by setting the `biblatex` YAML file variable (FIXME: this is currently untested, and I’m not sure how it works).

If the author provided their bibliography in the classic BibTeX format instead of BibLaTeX, you can use the [convertbibliography](https://github.com/twsh/Convertbibliography) script to convert it.

## LaTeX Configuration

Typesetting of our final journal article PDFs requires a fairly recent installation of LaTeX (which includes, at least, BibLaTeX and XeLaTeX). You will also need to configure your LaTeX environment with the custom PTPBio article class. For this, you’ll need to do the following (once):

1. Go clone a copy of the [PTPBio production repository.](https://github.com/ptpbio/ptpbio-production) This repo includes our custom LaTeX classes that we use for the journal.

2. Install those files into your LaTeX tree. You will need to create a `texmf` directory (the directory which contains custom TeX files), at the location that is appropriate for your platform. (On Linux, this is often `~/texmf` or `~/.texmf`; on Mac OS X, this is often `~/Library/texmf`.) This is called, in TeX speak, `TEXMFHOME`.

   Create the directory `TEXMFHOME/tex/latex/ptpbio`. Copy into that directory the `ptpb.cls` and `ptpbio-logo.png` into that directory, which will make them available to your TeX system. **NOTE:** Don’t forget to occasionally go update these files!

3. Install the PTPBio fonts – the Adobe Caslon Pro font series – in your system font directory. You can get these fonts from one of the other editors. Note that XeLaTeX uses the fonts that your system has installed in the normal way, not any kind of special TeX fonts, so the Caslon fonts do not need to be installed under `TEXMFHOME`.

   You also need to download and install a copy of the [Academicons font](https://jpswalsh.github.io/academicons/) if you don’t have it already.



