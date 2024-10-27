In general, the typesetting process involves:

1. Taking the author’s original documents, regardless of their format, and converting them into a Markdown manuscript.

2. Creating a metadata file that describes the authors, keywords, title, etc., in a way that will be readable by Pandoc.

3. Generating a publishable PDF version of the article, as well as a DOCX version that we submit to Michigan Press for conversion into XML.

## The Process

To typeset an article, follow (more or less) the following procedure:

### Initial Steps

1.  **Create a repository for the paper.** Each paper will need a Github repository. We traditionally name these based on the author’s last name and the first word of the title, `LastName-FirstWord` (e.g., `Darwin-Origin`). Note that, of course, these should be **private** repositories.

    It is **very** important that the latest versions of **all** files be put into this repository, and that the repository be kept up to date. This will ensure that production could be handed off to someone else in the case of a personal emergency.

    We have a repository template that can be used to save time and effort here. Visit <https://github.com/ptpbio/production-repo-template>, and click on the “Use this template” button in the top right. Select “Create a new repository” below, and you’ll get a new production repository with a pre-configured `latexmkrc` and `gitignore` file.

2.  **Fetch final paper files.** The paper in question should be present in Janeway, in the “Typesetting Plugin” phase of the system. You should also have already been assigned as typesetter for the paper. This should allow you to see whatever the final files are that were accepted at the end of the process by the [[Executive Editor]] (whether DOCX, TeX, or something else, and possibly including figure files or other supplementary info).

    It’s of course possible that something might be missing at this stage. If that’s the case, let the [[Executive Editor]] know ASAP; it’s their responsibility to chase down those files at this stage.

3.  **Build the metadata file.** There is a script in the `ptpbio-production` repository that can generate a basic version of the YAML file (called `metadata.yml`) that we need to provide all of the paper’s metadata. Run `create-metadata` in the repository directory, follow the prompts, and then edit the file that results to make sure everything looks right.

From here, the process diverges depending on the format in which the author has submitted the manuscript.

### Non-LaTeX Manuscripts

1.  **Convert the manuscript to Markdown.** Start by converting the author’s document to Markdown (except in the *very* rare case that it was actually submitted as Markdown, which we do allow). Run:

    ```sh
    pandoc "Manuscript Final Revised Final.docx" -o author-submitted.md
    ```

2.  **Edit the Markdown.** Perform a set of standard editing steps on the Markdown file that results.

    - Section headings should be simple Markdown headers (like `#` and `##`), without section numbers (as Pandoc will automatically number sections).
    - Figures, figure legends, and tables will almost certainly require some assorted and perhaps inventive editing.
    - Other changes that are easily done via find-and-replace are good to do now, like replacing hyphens with dashes between numbers.

    It's also important here to ensure that bibliographies conform to house style. The [[Executive Editor]] should have largely done this already, but conversion steps might have introduced some errors. See the [[Copyediting]] document for more information about stylistic concerns.

3.  **Build a TeX version.** You should now be able to build a TeX version of the document by calling Pandoc, passing in the path to the `ptpbio-template` file in the `ptpbio-production` repository:

    ```sh
    pandoc -f markdown -t latex author-submitted.md -o author-submitted.tex --standalone --metadata-file=metadata.yml --template=(path-to-ptpbio-template.tex)
    ```

4.  **Edit the TeX version.** A few standard tweaks need to be performed here:

    - Move the bibliography from the body of the text to where it should appear in the TeX template.
    - Make sure there is no duplicated content (like the title, abstract, or acknowledgments, which have all been added to the template from the metadata file).

Skip the next subsection and head to Final Steps.

### LaTeX Manuscripts

1.  **Create a LaTeX template.** The easiest way to quickly generate a template LaTeX file for the typesetting process is to generate an “empty” Markdown file and use Pandoc to transform that, along with our metadata, into a blank template. Run:

    ```sh
    touch empty.md
    pandoc -f markdown -t latex empty.md -o template.tex --standalone --metadata-file=metadata.yml --template=(path-to-ptpbio-template.tex)
    ```

2.  **Adapt the author’s file.** You now need to take the empty TeX template that was just generated and add the author’s document. This process will differ, depending on whether the bibliography is present in Bib[La]TeX, or whether there is an included `.bbl` file, etc., etc.

3.  **Edit the TeX file.** See the [[Copyediting]] document for more information about stylistic concerns. Especially important here is to double-check the bibliography, and to see that any special mathematics that the authors have used are still compiling correctly with our fonts.

### Final Steps

1.  **Make a proofs version.** Copy the initial TeX file to `proofs.tex`. Add the class option `proofs` to the `ptpb` document class (`\documentclass[proofs]{ptpbio}`). This adds line numbers so that you can propose corrections, if needed. If you had any questions for the authors while editing, make sure to prepare them to be sent to the author.

2.  **Send proofs for approval.** Send the proofs, along with any questions to the authors, for final approval. The best way to do this is in Janeway itself, so that the sending of the e-mail will appear in the document log. Visit Janeway, click on “Logs, Documents and More” at the top right, and then click “Archive Page.” Under “Correspondence Author” right at the top of this page, you will see the name of the corresponding author, and then a small envelope icon. Clicking on the envelope icon will pop up a window that allows you to compose a mail to the author and attach the proofs.

    Note that when the authors return their comments on the proofs, if there have been changes to the title, abstract, or keywords, these changes need to be incorporated in Janeway! Go to the Janeway page for the paper, click “Logs, Documents and More” in the top right, and then click “Edit Metadata” to change the abstract.

3.  **Finalize the document.** Create a “final” version of the TeX document, including the author’s requested changes, if any.

4.  **Convert to DOCX.** How we do this depends on the format of the bibliography, thanks to a difficulty with Pandoc conversion.

    1.  If the bibliography of the paper was prepared (1) manually/from Word, or (2) via BibTeX/natbib, then you can straightforwardly convert the document from TeX to DOCX using Pandoc. Run:

        ```sh
        pandoc -f latex -t docx final.tex -o final.docx --standalone --metadata-file=metadata.yml --number-sections
        ```

    2.  If the bibliography was prepared with BibLaTeX, then this direct conversion will not work, because the BibLaTeX-generated bibliography is invisible to Pandoc. Instead:

        - Copy `final.tex` to `convert.tex`.
        - In `convert.tex`, just under the `\documentclass` command, add `\usepackage{biblatex2bibitem}`.
        - Head to the bottom of the document, and change `\printbibliography[heading=none]` to `\printbibitembibliography`.

        Run `latexmk convert` and then open up `convert.pdf`. Head to the bottom of the file, and in the PDF you will see the bibliography, converted into a classic BibTeX-format bibliography that you can copy and paste out into a new TeX file. Create a new file, `docbib.tex`, containing:

        ```tex
        \documentclass{article}
        \usepackage{hyperref}
        \makeatletter
        \renewcommand\@biblabel[1]{}
        \makeatother
        \begin{document}
        \nocite{*}
        
        % paste the generated bibliography here
        
        \end{document}
        ```

        Finally, run

        ```sh
        htlatex docbib.tex
        ```

        which will produce `docbib.html`. Copy-paste the formatted bibliography from your browser directly into the DOCX file.

5.  **Edit the DOCX.** A few tweaks will usually need to be made to this DOCX file. Places where there are often issues include:
   
    1. the footnote indicators for author affiliations
    2. the list of keywords
    3. extra text around the bibliography
   
    Give the rest of the DOCX a quick check as well, particularly if the author has used unusual mathematical constructs, which might need to be patched up in the equation editor (sigh). This will be processed further by a contractor, so it does not need to be 100% perfect.

6.  **Upload the results.** Go back to the page in Janeway in the Typesetting Plugin for this article. The PDF version should be uploaded in the “Current Galleys” section, by clicking on the “Upload New Typeset File” button. Make sure the “Label” for this file indicates something like “Typeset PDF Version.”

    The clean DOCX version, on the other hand, needs to be uploaded into the “Files for Typesetting” section. This is a bit more complicated. You’ll need to go to the “Logs, Documents and More” button at the top right of the article page, and click on “Document Management.” Then, on that page, click on the “Upload File” button at the bottom. Give it the label of “Final DOCX Version for XML” and upload the DOCX as a “Manuscript File.”

    All source figure files should also be uploaded under the “Files for Typesetting” section. Make sure they are labeled something like “Figure N (final)” or similar, so that the press will be able to see them.

7.  **Archive the repository.** When the paper’s final versions are uploaded to Janeway and all typesetting work is done, head back to Github and archive the repository (Settings -> Archive this repository). Note that you should **not** delete the repository; if we ever need to issue corrections or retractions, it is important that we have the history of the typesetting process preserved.

8.  **Contact the Executive Editor.** When an issue is finally done and ready to be shipped to the press, the [[Executive Editor]] will take back over.

## Bibliography Generation

### BibTeX

If the author provided their bibliography as a `.bbl` file, or if they directly pasted the `thebibliography` environment into their source TeX document, then you can adapt the classic LaTeX package `natbib` to produce our bibliography format with a few lines of code that are located in `snippets/natbib.tex` in the production repository.

### BibLaTeX

If you receive a `.bib` file and can regenerate the bibliography for the author, then there is a code snippet in the production repository (`snippets/biblatex.tex`) that can generate the house style using BibLaTeX (using `biblatex-chicago`). This is also available in the template by setting the `biblatex` YAML file variable (FIXME: this is currently untested, and I’m not sure how it works).

If the author provided their bibliography in the classic BibTeX format instead of BibLaTeX, you can use the [convertbibliography](https://github.com/twsh/Convertbibliography) script to convert it.

## LaTeX Configuration

Typesetting of our final journal article PDFs requires a fairly recent installation of LaTeX (which includes, at least, BibLaTeX and XeLaTeX). You will also need to configure your LaTeX environment with the custom PTPBio article class. For this, you’ll need to do the following (once):

1. Go clone a copy of the [PTPBio production repository.](https://github.com/ptpbio/ptpbio-production) This repo includes our custom LaTeX classes that we use for the journal.

2. Install those files into your LaTeX tree. You will need to create a `texmf` directory (the directory which contains custom TeX files), at the location that is appropriate for your platform. (On Linux, this is often `~/texmf` or `~/.texmf`; on Mac OS X, this is often `~/Library/texmf`.) This is called, in TeX speak, `TEXMFHOME`.

   Create the directory `TEXMFHOME/tex/latex/ptpbio`. Copy the `ptpb.cls`, `ptpbio-logo.png`, `cc.pdf`, and `cc-by.pdf` files into that directory, which will make them available to your TeX system. **NOTE:** Don’t forget to occasionally go update these files!

3. Install the PTPBio fonts in your system font directory. Note that XeLaTeX uses the fonts that your system has installed in the normal way, not any kind of special TeX fonts, so these fonts do not need to be installed under `TEXMFHOME`.

   - Adobe Caslon Pro (get these from one of the other editors)
   - the `academicons.ttf` font from: https://jpswalsh.github.io/academicons/
   - the `texgyrepagella-math.otf` font from: https://ctan.org/tex-archive/fonts/tex-gyre-math/opentype



