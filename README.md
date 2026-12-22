# Web Analyzer — Offline webpage analysis

A Python learning project for analyzing **saved webpage metadata and content**. It demonstrates JSON processing, structured extraction and keyword frequency analysis without making network requests in its example workflow.

## What it does

The main program reads a saved webpage record from `sample_data/1.json`, passes it to the analysis module, and displays metadata and content including the URL, response status, title, links, images, headings, paragraphs and keyword frequencies.

## Run locally

Requires Python 3, the included `sample_data/1.json` fixture and `stopwords.txt`. The visible analysis code uses Python's standard library.

```bash
python main.py
```

Run from the repository root. A local smoke test on December 22, 2026, using the repository’s included sample record, stopword file and source modules completed successfully (exit code 0 and all ten expected output sections). This is not comprehensive test coverage.

## Scope and attribution

This repository is a fork of the original [buckyroberts Web-Analyzer project](https://github.com/buckyroberts/Web-Analyzer). It is a tutorial-based learning project rather than a live crawler, vulnerability scanner or penetration-testing product. Preserve original author attribution and applicable license terms.

## Next steps

- Add test fixtures and automated checks for missing fields and malformed JSON.
- Separate parsing from presentation.
- Add regression tests for the verified example and clearly document input schema.

