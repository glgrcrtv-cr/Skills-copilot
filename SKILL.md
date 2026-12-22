---
name: source-code-token-optimization
description: >-
  Use when auditing or reducing the token footprint of source files in a software
  project, comparing code-only token counts, or preparing a final set of project
  files while excluding development discussion, comments, and non-deliverable
  artifacts from the measurement.
---

# Source Code Token Optimization

## Purpose

Measure and, when requested, reduce the token footprint of the source files that
will actually be delivered or used to build a project. Preserve program behavior,
buildability, compatibility, security, and maintainability. A smaller token count
is not permission to make unsafe or opaque transformations.

This skill measures the **final project artifact**, not the tokens consumed by the
model, chat history, planning, tool calls, or the development process.

## Core rules

1. Define the project boundary before counting: include only files that belong to
   the final deliverable or are required to build, configure, test, or run it.
2. Exclude conversation text, prompts, reasoning, explanations, discarded drafts,
   temporary files, generated logs, and unrelated documentation from the code-only
   metric.
3. Exclude ordinary source comments from the reported code-only token count:
   line comments, block comments, and markup comments. Do not remove comments
   blindly from deliverable files.
4. Preserve comments that are operationally significant, including license and
   copyright notices, compiler/build directives, annotations, formatter/linter
   directives, conditional-compilation markers, documentation consumed by
   generators, and tool-specific directives.
5. Ignore whitespace-only lines and normalize unnecessary whitespace only when
   the language grammar and project tooling make the transformation safe.
6. Never remove or rewrite string literals, template literals, regular expressions,
   annotations, decorators, preprocessor directives, configuration values, or
   markup text merely because they look like comments or consume tokens.
7. Count configuration and structured text files (for example JSON, XML, YAML,
   TOML, Gradle, and project manifests) when they are part of the deliverable.
8. Report binary assets separately by file count and size. Do not pretend they have
   a meaningful source-code token count.
9. Do not count generated or vendored files by default if they are not authored or
   required project inputs. Include them when the user explicitly asks for the
   complete build input footprint; state the policy used.
10. Do not claim exact token counts unless the exact tokenizer and version used
    are known. Tokenization depends on the target model/tokenizer.

## Workflow

### 1. Establish scope

Identify the repository or supplied file set and determine which files are:
- final source files;
- required build/configuration inputs;
- tests or fixtures included in the deliverable;
- generated, vendored, temporary, or excluded assets.

If scope cannot be determined, ask one focused question before changing files.
Never silently omit a file that is necessary to build or run the project.

### 2. Produce a baseline

Before editing, record:
- included file paths and file types;
- excluded paths and reasons;
- raw bytes and line counts where available;
- code-only token count using the requested tokenizer;
- whether the count is exact for that tokenizer or an estimate.

For code-only measurement, remove ordinary comments from a **measurement copy**
using a language-aware parser or lexer where available. Do not mutate the original
files just to calculate the metric. If no safe parser exists, mark the result as
approximate and explain which comment syntax may have been misclassified.

### 3. Identify safe savings

Prefer, in order:
- remove duplicate or unreachable source that is proven not to be part of the
  build/runtime path;
- remove unused imports, declarations, assets, and dependencies only after
  checking references and build behavior;
- consolidate genuinely duplicated logic when doing so does not increase
  complexity or alter behavior;
- normalize formatting or minify only when the language/toolchain supports it and
  the resulting artifact remains maintainable or a readable source copy is kept;
- reduce verbose representations only when the language semantics are preserved.

Do not optimize solely for character count. The tokenizer's output is the metric.
A shorter file can tokenize to the same or a larger number of tokens.

### 4. Apply changes conservatively

- Keep a recoverable copy or use version control before editing.
- Make minimal, reviewable changes.
- Do not change public APIs, serialized formats, protocol fields, identifiers,
  ordering-sensitive data, or user-visible text unless explicitly authorized.
- Preserve platform compatibility and declared language/runtime versions.
- Do not strip legal notices or security-related comments.
- If a transformation is uncertain, leave the source unchanged and report the
  potential saving as unverified.

### 5. Verify equivalence

After each meaningful change:
- run formatting, lint, static analysis, and relevant tests available in the
  project;
- build the project using its documented toolchain when possible;
- compare behavior-sensitive outputs or public interfaces where appropriate;
- inspect the diff for accidental changes to literals, directives, resources, or
  configuration.

A successful build alone does not prove behavioral equivalence. If tests or builds
cannot be run, state that limitation explicitly and do not label the result
verified.

### 6. Recount and report

Recount the final included files using the same tokenizer, version, scope, and
comment policy as the baseline. Report:

- baseline and final code-only token counts;
- absolute and percentage change;
- files changed and the nature of each change;
- files excluded and why;
- tokenizer name/version, or that the count is an estimate;
- tests/builds run and their results;
- unresolved risks or unverified transformations.

Use:

`token_savings = baseline_tokens - final_tokens`

`percent_saved = 100 * token_savings / baseline_tokens`

If `baseline_tokens` is zero, report the percentage as not applicable.

## Counting policy

The primary metric is **code-only tokens in the final deliverable**:

- Count executable source, declarations, required configuration, and other
  machine-consumed textual project inputs.
- Exclude ordinary comments and whitespace-only lines from the metric.
- Retain operational directives and any text that changes build/runtime behavior.
- Count string contents and user-facing text embedded in source because they are
  part of the program's behavior.
- Keep documentation and development-process text outside the code-only metric.
  If documentation is itself a required deliverable, report it in a separate
  documentation metric rather than mixing it into code-only tokens.

When exact tokenization is unavailable, use a named tokenizer compatible with the
target model if possible. Otherwise provide a clearly labeled estimate and never
present character counts or word counts as token counts.

## Safety boundaries

Never:
- delete comments or whitespace with broad regular expressions across mixed
  languages without checking strings, literals, and directives;
- remove license headers, shebangs, compiler pragmas, build tags, or formatter
  directives as ordinary comments;
- modify minified/generated vendor files unless explicitly requested;
- sacrifice correctness, security, accessibility, compatibility, or stability to
  reduce tokens;
- claim savings based only on deleted comments if the reported metric already
  excluded those comments;
- claim that this process reduces conversation/API billing tokens. It only
  measures the selected project files.

## Output format

Return a concise audit with these fields:

1. **Scope** — included and excluded file sets.
2. **Tokenizer** — exact tokenizer/version or estimate method.
3. **Baseline** — code-only tokens.
4. **Final** — code-only tokens.
5. **Savings** — token and percentage reduction.
6. **Changes** — files and transformations.
7. **Verification** — tests, lint, and build results.
8. **Limitations** — anything not verified.

If the user asks only for measurement, do not edit files. If the user asks for
optimization, propose or apply only changes within the authorized scope and verify
them before claiming success.
