---
name: company-common-knowledge
description: Use when the task involves microalgae knowledge, algae knowledge, or when the user explicitly asks for company-common-knowledge that should be answered from the microalgae knowledge folder.
---

# Company Common Knowledge

Use this skill to navigate to the microalgae knowledge folder.

Read the local knowledge directory before answering microalgae or algae questions:

`/mnt/data/openlist/openlist-files/knowledge_temp/knowledge/microledge`

When using that directory:

1. List or search files under `/mnt/data/openlist/openlist-files/knowledge_temp/knowledge/microledge`.
2. Read the most relevant files completely before answering.
3. Prefer Markdown files first, then text or structured data files if present.
4. Cite the local file paths used in the answer.
5. If `/mnt/data/openlist/openlist-files/knowledge_temp/knowledge/microledge` is missing or empty, tell the user that the microalgae knowledge folder is unavailable or empty.
