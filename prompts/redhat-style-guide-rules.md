---
name: Red Hat Supplementary Style Guide - Short Description Rules
description: Complete rules extracted from the Red Hat supplementary style guide (structure.adoc) for writing short descriptions (abstracts) in documentation modules, including character limits, style rules, examples, and module-type-specific guidance.
type: reference
---

# Red Hat Supplementary Style Guide - Short Description Rules

Source: https://redhat-documentation.github.io/supplementary-style-guide/#shortdesc
Raw file: https://raw.githubusercontent.com/redhat-documentation/supplementary-style-guide/main/supplementary_style_guide/style_guidelines/structure.adoc
Last verified: 2026-04-10

## Definition

Every module and assembly must include a _short description_, formerly called an _abstract_. A short description provides a high-quality summary for both readers and AI-powered search tools.

## Character Limits (HARD REQUIREMENT)

- **Minimum**: 50 characters
- **Maximum**: 300 characters
- Any information exceeding 300 characters MUST go in a separate paragraph(s) -- it cannot be part of the short description.

## Formatting and Tagging

- In AsciiDoc: label with `[role="_abstract"]`
- In DITA: tag with `<shortdesc>`
- Do NOT start a module or assembly with an admonition, even Technology Preview admonitions. Always provide a short description first.

## Placement in Procedures

- Short description appears between the module title and the prerequisites section.
- Additional information goes in new paragraph(s).
- In AsciiDoc: additional information displays BEFORE prerequisites.
- In DITA: additional information displays AFTER prerequisites.

## Core Principles

1. **Include user intent**: Explain WHAT the user must do and WHY they must complete that action. Build upon the title -- do not repeat it.
2. **Write for AI and search**: Short descriptions are a primary source of metadata for LLMs and search engine link previews. Human-verified summaries reduce AI misinterpretation risk and save processing time.
3. **No DITA-incompatible structures**: Do not use bulleted lists or multiple paragraphs in the short description itself.

## Style Guidelines

- **Active voice, present tense**: Write in plain English using simple, direct sentences.
- **Customer-centric language**: Use "You can... by..." or "To..., configure...".
- **No self-referential language**: Do NOT use "This topic covers...", "Use this procedure to...", "This section describes...".
- **No feature-focused language**: Focus on what USERS can accomplish, not what the PRODUCT does. Do NOT use "This product allows you to...".
- **Make modules findable and reusable**: Include the product name in either the title or the short description.

## Complex Procedures

- If documenting 2+ ways to complete the same procedure, use the short description to explain WHY users would choose one method over another.
- For complex procedures with multiple sub-procedures, include some of the key tasks.

## Official Examples from the Style Guide

### Assembly Example

Title: _Configuring compliance policy deployment methods_

**Original (BAD):** "Use one the following procedures to configure Satellite for the method that you have selected to deploy compliance policies. You will select one of these methods when you later create a compliance policy."

**Rewrite (GOOD):** "To choose the appropriate method for your infrastructure [why], review the compliance policy deployment options in Red Hat Satellite [what]. Understanding the Ansible method, Puppet method, and manual method helps you plan your deployment effectively [why]."

### Procedure Example

Title: _Create an organization_

**Original (BAD):** "Use this procedure to create an organization. To use the CLI instead of the Satellite web UI, see the CLI procedure."

**Rewrite (GOOD):** "Create organizations to divide resources among multiple teams [why]. Assign content and subscriptions to each organization or team, based on ownership, purpose, or security level [what]."

### Concept Example

Title: _Comparison between warm and cold migration_

**GOOD:** "You can minimize virtual machine downtime by choosing an appropriate migration path for your workload. Warm migration runs in the background to keep applications active, but cold migration requires a full shutdown and is safer. Both methods provide similar transfer speeds."

### Reference Example

Title: _The Supplementary repository_

**GOOD:** "The Supplementary repository includes proprietary-licensed packages that are not included in the open source Red Hat Enterprise Linux repositories. Software packages in the Supplementary repository are not supported. The Application Binary Interfaces (ABIs) are also not guaranteed for these packages."

## What the Style Guide Says About Each Module Type

### Concept Module Introductions
- Single, concise paragraph answering: What is the concept? Why should the user care?
- Helps readers decide if the topic is relevant to them.

### Procedure Module Introductions
- What the user accomplishes and why it benefits them.
- Context: where/when performed, special considerations.
- Include keywords for SEO.

### Reference Module Introductions
- Single, concise paragraph providing a quick overview.
- Should directly answer: "What is this?"

### Assembly Introductions
- Explain what users accomplish by working through the assembled modules.
- Provide situational context.
- Often reword the underlying user story.
