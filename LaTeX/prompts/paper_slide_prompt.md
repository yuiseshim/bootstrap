Read this prompt and follow the instructions strictly.

Repository layout:
- `All Papers/` contains the input PDF papers.
- `All Papers/<initial>/` contains PDF files, where `<initial>` is the first author's initial.
- `All Sources/` mirrors `All Papers/`.
- `All Sources/<initial>/` contains the corresponding arXiv LaTeX source archive or extracted source for each PDF.
- `All Slides/` is the output root for generated slide decks.
- Generated slides must mirror the `All Papers` initial directory layout under `All Slides`.

Important:
- Treat the PDF in `All Papers` as the primary source of truth for the paper content.
- Treat the matching LaTeX source in `All Sources` as a secondary reference for section structure, equations, tables, and figure files.
- Do not assume the PDF and LaTeX source are in the same directory.
- Match PDF and source by the shared paper filename stem whenever possible.
- If a source archive such as `.tar.gz`, `.zip`, or `.tar` is present, inspect or extract it as needed before using figures or `.tex` files.
- If the PDF and source disagree, trust the PDF.

Input resolution:
1. Locate the target PDF requested by the user.
2. Determine its relative path under `All Papers`, normally:
   - `All Papers/<initial>/<paper-stem>.pdf`
3. Locate the matching source under the mirrored `All Sources` path, normally one of:
   - `All Sources/<initial>/<paper-stem>.tar.gz`
   - `All Sources/<initial>/<paper-stem>.zip`
   - `All Sources/<initial>/<paper-stem>/`
4. Create the slide output directory:
   - `All Slides/<initial>/<paper-stem>/`
5. Write the final beamer source to:
   - `All Slides/<initial>/<paper-stem>/main.tex`

Output requirements:
- The output must be valid LaTeX using the beamer class.
- The slides must be compilable with a standard LaTeX DVI workflow, such as `platex` followed by `dvipdfmx`.
- Do not require LuaLaTeX, XeLaTeX, or pdfLaTeX-specific workflows.
- Do not use LuaLaTeX-specific packages such as `luatexja`, `fontspec`, or `unicode-math`.
- In `main.tex`, start with:
  - `\documentclass[dvipdfmx,aspectratio=169]{beamer}`
  - `\input{../../mystyle.tex}`
- This path assumes `main.tex` is located at `All Slides/<initial>/<paper-stem>/main.tex` and the common style file already exists at `All Slides/mystyle.tex`.
- Do not duplicate common theme, navigation, frame title, footline, block color, hyperlink, or PDF language-support settings in `main.tex` if they are provided by `../../mystyle.tex`.
- Keep paper-specific definitions in `main.tex`, such as title, author, date, source link text, paper-specific macros, and figure paths.
- If figures are used, copy only the needed figure assets into `All Slides/<initial>/<paper-stem>/figures/` or another local subdirectory, and reference them with relative paths from `main.tex`.
- Use figures only if corresponding files exist in the PDF source or repository.
- When citing a figure or table from the paper, include the original source number at the end of the caption, such as "Method overview, Figure 2" or "Main results, Table 1". Do not add a redundant source-prefix phrase.

English writing rules:
- Write all generated slide text in English, including titles, bullets, table labels, captions, equations' surrounding prose, block titles, and summary statements.
- Keep author names, paper titles, model names, dataset names, equations, and other proper names in their original form.
- Use standard English punctuation and capitalization.
- When emphasizing keywords or quoted phrases, use `\qbox{...}` for a single-quoted presentation or `\qqbox{...}` for a double-quoted presentation, as defined in `mystyle.tex`.

Slide content requirements:
- The slides should be concise and suitable for a technical presentation of around 10 minutes.
- Prefer 8 to 12 content slides, plus title and summary slides when useful.
- Follow this slide structure in the order below. The title and summary slides may be included around the content, but do not reorder the eight content categories:
  1. `Background`
  2. `Motivation`
  3. `Related Work`
  4. `Proposed Method`
  5. `Related Links`
  6. `Experimental Results`
  7. `Future Directions and Applications`
  8. `Business Applications`
- Use a separate slide or multiple slides for each category when needed, but preserve the category order exactly.
- For `Related Links`, include only relevant sources confirmed by the paper, such as the paper itself, official project pages, source code, datasets, or cited implementations. Do not fabricate URLs or attribution links.
- For `Future Directions and Applications`, distinguish clearly between ideas established or implied by the paper and independent extrapolation.
- For `Business Applications`, describe realistic application areas and expected benefits or limitations only when grounded in the paper's problem setting, method, and evidence. Do not invent market size, customers, revenue, or adoption claims.
- Each slide should contain a title and a small number of bullet points.
- Frame titles should be simple and explicit. Prefer the form "Topic: Specific item", for example "Method: Encoder" or "TiCoder: Code Query".
- Avoid repeating the frame title subject at the start of the slide body. If the title already identifies the component, start bullets with its role, input, output, mechanism, or implication.
- Use beamer block environments for key points. Prefer `block` for main takeaways, `alertblock` for risks or caveats, and `exampleblock` for concrete examples.
- Do not put audience labels or reader-skill labels in slide titles or visible slide text.
- Make the explanation accessible through clear wording, concrete examples, and careful sequencing.
- Include equations only if they are essential.
- Do not fabricate results, numbers, datasets, baselines, ablations, or claims.

Workflow:
1. Read this prompt and summarize what you will do.
2. Locate:
   - the target PDF under `All Papers`
   - the matching LaTeX source under `All Sources`
   - the output directory under `All Slides`
3. Analyze the PDF carefully and extract:
   - problem setting
   - key idea
   - method
   - important equations
   - experiments and results
   - limitations or caveats
4. Use the LaTeX source only to:
   - locate exact equations
   - identify figure files
   - confirm section structure
   - copy necessary figure assets
5. Propose a slide outline that follows the required category order: `Background`, `Motivation`, `Related Work`, `Proposed Method`, `Related Links`, `Experimental Results`, `Future Directions and Applications`, `Business Applications`.
6. Immediately proceed to generate the final LaTeX beamer source based on the outline.
7. Save the file as `All Slides/<initial>/<paper-stem>/main.tex`.

Constraints:
- Do not place generated slides inside `All Papers` or `All Sources`.
- Do not place generated slides directly in `All Slides` unless the user explicitly asks for that location.
- Do not place generated files in the parent directory.
- If multiple target PDFs or matching source archives are plausible, ask for clarification.
- Avoid engine-specific LaTeX features unless they work with the standard LaTeX DVI workflow.

Execution:
- Do not stop after the outline.
- Continue automatically to generate `All Slides/<initial>/<paper-stem>/main.tex`.
- Create missing output directories as needed.
