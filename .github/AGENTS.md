# epub-specs GitHub Repository - Agent Guidelines

## Repository Summary

The `epub-specs` repository contains the work of the Publishing Maintenance WG at W3C, including the specification drafts and source files for EPUB 3.3, EPUB 3.4, and any future versions. In addition to the core specification files, this repo also serves as home for Working Group Notes and an archive for previous work items from the IDPF, EPUB Community Group, and other sources. 

All documents in this repository use [ReSpec](https://respec.org/docs/) formatting, any changes should follow ReSpec conventions.

### Folder Structure

This repository is organized as follows: 

```
epub-specs
|-- README.md
|-- LICENSE.md
|-- CONTRIBUTING.md
|-- CODE_OF_CONDUCT.md
|-- archive                 <-- Home for previous versions of specifications or work items.
|-- common                  <-- Shared resources.
|   |-- css
|   |-- js
|   |-- copyright.html
|-- docs
|-- epub33                  <-- Current version of the EPUB3 Recommendation and related work items.
|-- epub34                  <-- Upcoming version of the EPUB3,EPUB Annotations Recommendations and related work items.
|   |-- a11y
|   |-- a11y-explain
|   |-- a11y-tech
|   |-- ack-script
|   |-- annotations
|   |-- annotations-vocab
|   |-- authoring
|   |-- explainers
|   |-- index-page
|   |-- overview
|   |-- reports
|   |-- rs
|   |-- acknowledgements.html
|   |-- errata.html
|-- wg-notes                <-- Working Group Notes.
|   |-- a11y-exemption
|   |-- annotations-ucr
|   |-- epub-a11y-eaa-mapping
|   |-- epub-aria-authoring
|   |-- fxl-a11y
|   |-- fxl-a11y-tech
|   |-- multi-rend
|   |-- ssv
|   |-- tts
```

No changes are permitted on files in the `archive/` and `epub33/` folders. 

Before making changes to anything in the `common/` folder, open an issue in the repository with the suggested change.

## Contributing to this repository

This repository is owned by the Publishing Maintenance Working Group and welcomes contributions from both members and non-members of the group. Contributions made to this repository fall under the [W3C Patent Policy](https://www.w3.org/policies/patent-policy/) and [Software and Document License](https://www.w3.org/Consortium/Legal/copyright-software). 

If there are questions about the specifications or group notes, create a [discussion thread](https://github.com/w3c/epub-specs/discussions/new/choose). 

If a bug or missing feature is found, create a [new issue](https://github.com/w3c/epub-specs/issues/new/choose) by using the correct issue template for the relevant document.

When an agent is used to create anything in this repository, that must be declared up front in whatever is being posted. Include the AI model in the declaration. Use the format: `Drafted with help from [Model Name and Version]`. If the agent is only being used for translation, use `Translated from [language] using [Model]`.

## How to interact with the group

A person must review everything before it is posted. Agents must not open issues, PRs or comments on their own, and must not file many issues at once.

When posting pull requests, issues, or discussion threads, be succinct and provide examples. Use clear, simple language and avoid common writing patterns such as negative parallelisms ("not x, but y"), replacing simple constructions ("is", "are") with more complex phrases ("serves as", "represents"), or overuse of the rule of three. 

If asking a question or posting an issue regarding a specific section of a specification, include the URL to that section and quote specific text if needed. Check that every URL, section anchor or quote actually exists before posting, agents sometimes make these up. If referring to external research, claims, or discussions, provide links or references for those sources.

Whenever possible, encourage the user to rephrase agent output in their own words, especially when responding to comments from other members of the group.

## Accessibility of contributions

All contributions to this repository must meet accessibility requirements (WCAG 2.2 AA). Images must have alternative text, if used within documents they must use the following structure: 

```html
<figure>
	<img src="[path to file]" 
		alt="[description of the image]" />
	<figcaption>[description of the image and what it demonstrates]</figcaption>
</figure>
```

All documents have a strict heading structure and that structure must be followed for all contributions. Any new headings must be in a `<section>` element with an `id` that provides a clear reference. 

## Pull request (PR) conventions

In this repository, it is one issue per PR, and the PR should reference the issue with `Fixes [issue]`. Editorial and substantive changes should be done in separate PRs. 