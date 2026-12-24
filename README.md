# Hi there 👋

I'm Paul Greenwood, a data scientist in Asheville, NC, focused on clinical ML evaluation: testing whether health data and models hold up before anyone depends on them.

A model that scores well can still fail where it's used: at a new hospital, at its alert threshold, or because its features quietly read the future. I test for those failures first. My leakage checks are merged into PyHealth, and when I moved a sepsis model from a medical to a surgical ICU, its AUROC barely changed but its clinical utility at the same alert threshold fell from 0.47 to 0.09. The background is clinical data at the UNC School of Medicine (Epic, FHIR, HL7, clinical NLP) and an MPS in Biomedical and Health Informatics.

## 🌱 Open source contributions

- **PyHealth**: leakage checks for clinical benchmark tasks. They catch inputs recorded after the prediction time, patients shared across splits, and preprocessing fitted on test data ([#1885](https://github.com/sunlabuiuc/PyHealth/pull/1885), merged).
- **Mozilla Firefox**: a small C++ cleanup in SpiderMonkey, the JavaScript engine. Landed for Firefox 164 ([bug 2097547](https://bugzilla.mozilla.org/show_bug.cgi?id=2097547)).
- **Hermit OS**: TCP keepalive support in the Rust kernel ([#2889](https://github.com/hermit-os/kernel/pull/2889), merged) and a fix for an ARM64 boot crash, moved from the Uhyve hypervisor into the kernel after review ([#2910](https://github.com/hermit-os/kernel/pull/2910), open).
- **uutils coreutils**: `chmod` reports an invalid mode the way GNU does, checked against GNU 9.7 on 29 modes ([#17716](https://github.com/uutils/coreutils/pull/17716), merged). Also word and width handling for `wc` in single-byte locales ([#17713](https://github.com/uutils/coreutils/pull/17713), open), GNU behavior for `rm` prompts on unreadable and non-empty directories ([#17711](https://github.com/uutils/coreutils/pull/17711), [#17748](https://github.com/uutils/coreutils/pull/17748), open), GNU-matching errors when an `mv` or `cp` target is not a usable directory ([#17746](https://github.com/uutils/coreutils/pull/17746), [#17757](https://github.com/uutils/coreutils/pull/17757), open), and `install` errors that name the file and the real reason it could not be created ([#17788](https://github.com/uutils/coreutils/pull/17788), open).
- **Mozilla Glean.js**: browser tests moved to W3C capabilities, so a patched dependency can go ([#2124](https://github.com/mozilla/glean.js/pull/2124), open).

## 🔨 What I'm building

**Evaluation and clinical ML**
- [**nopeek**](https://github.com/poglesbyg/nopeek): checks that a data pipeline never reads the future. It hides later data, reruns your real code, and compares the output. On [PyPI](https://pypi.org/project/nopeek/).
- [**sepsis-early-warning**](https://github.com/poglesbyg/sepsis-early-warning): early sepsis prediction on 40,336 ICU admissions from two hospital systems. AUROC is 0.82 on the test split and 0.80 at the second hospital, which stayed untouched until the end. The [report](https://poglesbyg.github.io/sepsis-early-warning/) covers where it fails too.
- [**fhir-rag**](https://github.com/poglesbyg/fhir-rag): question answering over FHIR records, with answers that cite the exact resources they rely on. Synthetic data only.

**Document ingestion and retrieval**
- [**lab_submission_rag**](https://github.com/poglesbyg/lab_submission_rag): extracts lab submission data from PDF and DOCX into seven structured categories, with a confidence score per field. Runs on Ollama, OpenAI or Claude.
- [**pdf_slurper**](https://github.com/poglesbyg/pdf_slurper): PDF table and metadata extraction into SQLite, with a CLI and a FastAPI web UI.
- [**bb_rag**](https://github.com/poglesbyg/bb_rag): a RAG engine in Rust with no vector database and no framework, written to understand the internals rather than import them.
- [**LitKG**](https://github.com/poglesbyg/LitKG): connects biomedical literature with knowledge graphs (CIViC, TCGA, CPTAC) to rank candidate associations. Runs on a local LLM by default.

**Agent tooling and Rust**
- [**capscan**](https://github.com/poglesbyg/capscan): shows what new abilities a crate gains between versions, such as unsafe code, network access or build scripts. On [crates.io](https://crates.io/crates/capscan), with an [MCP server](https://github.com/poglesbyg/capscan-mcp) for agents and a daily [tracker](https://poglesbyg.github.io/capscan-leaderboard/) of the top 100 crates.
- [**decidex**](https://github.com/poglesbyg/decidex): pulls engineering decisions out of git history and into `CLAUDE.md`, Cursor rules and Copilot instructions, so AI tools remember what you already decided. On [npm](https://www.npmjs.com/package/decidex).
- [**tracelet**](https://github.com/poglesbyg/tracelet): a minimal embeddable tracer for Rust services, without the OpenTelemetry dependency tree. On [crates.io](https://crates.io/crates/tracelet).

**Science and geospatial**
- [**ai-chipseq-mcp**](https://github.com/poglesbyg/ai-chipseq-mcp): applies ChIP-seq peak calling to transformer attention patterns, for model interpretability.
- [**usda-forest-viz**](https://github.com/poglesbyg/usda-forest-viz): downloads and maps USDA Forest Service geospatial datasets.

## 💼 Work

**Data Scientist, Leading Solutions LLC** (2025 to present)
Supporting USDA Forest Service Hurricane Helene recovery for the National Forests in North Carolina: analysis of more than 1,900 forest road segments, OCR for thousands of scanned survey documents, RAG systems, and ArcGIS Online automation.

**Product Manager and Developer, UNC Chapel Hill School of Medicine** (2023 to 2025)
Clinical LLM and NLP tools on Epic, FHIR, and HL7, a hospital readmission risk model, AI vendor evaluation and a data governance framework, and genomics pipelines (NCGenes).

**Program Coordinator, then Project Manager, UNC Chapel Hill** (2019 to 2023)
More than 20 concurrent research projects, plus EHR and precision analytics initiatives.

## 🛠️ Tech

- **AI and ML:** scikit-learn, PyTorch, RAG, LangChain, ChromaDB, MCP servers, LLM evaluation, OCR, NLP
- **Languages:** Python, Rust, TypeScript, SQL, R, Bash
- **Data and geospatial:** pandas, GeoPandas, ArcGIS Online and Pro, Plotly
- **Health informatics:** FHIR, HL7, EHR systems, clinical data pipelines
- **Infrastructure:** Linux (Fedora, CachyOS), Docker, Slurm, Git, CI/CD

## 🎓 Background

- **MPS, Biomedical and Health Informatics**, UNC Chapel Hill
- **BA, English**, UNC Chapel Hill
- **Additional coursework:** chemistry (UNC Greensboro), computer science (University of Bergen), linguistics (University of Oslo)

## 📄 Publications

- Foss et al. (2026), coauthor. [Expanding access to genomic analysis and reporting in research studies: The GENYSIS research core](https://doi.org/10.1017/cts.2026.10696). *Journal of Clinical and Translational Science*
- Wahl et al. (2021), coauthor as Paul O. Grant. [SARS-CoV-2 infection is effectively treated and prevented by EIDD-2801](https://doi.org/10.1038/s41586-021-03312-w). *Nature*

## 🌍 Languages

English (native) • Norwegian • Swedish • Danish

## 🤝 Open to collaborating on

Clinical ML evaluation • retrieval and document processing • agent tooling and MCP • open source research tools

## 🏔️ Otherwise

Voracious reader • mountain biking • backcountry skiing • hiking • camping • cooking • acoustic guitar

## 📫 Connect

[LinkedIn](https://linkedin.com/in/poglesbyg) · [Portfolio](https://poglesbyg.github.io) · [Email](mailto:poglesbyg@gmail.com)
