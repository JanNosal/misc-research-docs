# Links in PR descriptions that open in GitHub, VS Code and IntelliJ

**Question.** A pull request description links to files: a file at a line, or the file's diff. Is there one link format that opens the target inside whichever tool you are reading the PR in? The tools are GitHub in the browser, VS Code with the GitHub Pull Requests extension, and IntelliJ IDEA's built-in GitHub integration.

**Answer.** Not without setup. Two github.com link formats work on GitHub and also open in VS Code's editor. IntelliJ sends every github.com link to the browser, and no setting changes that. To cover IntelliJ, either add a second `jetbrains://` link next to each reference, or redirect IntelliJ's browser on your machine.

Tested in December 2026 with GitHub.com, VS Code 1.148 with GitHub Pull Requests 0.182.0, and IntelliJ IDEA 2026.1.4 (build 261.26222.65), on macOS.

## Results

| Link format | GitHub web | VS Code | IntelliJ |
|---|---|---|---|
| PR diff link: `https://github.com/O/R/pull/N/files#diff-<hash>R42` | Opens the file's diff at line 42 | **Opens the PR diff in the editor at line 42** | Opens the browser |
| Permalink with full SHA: `https://github.com/O/R/blob/<40-char sha>/path#L42` (or `#L41-L43`) | Opens the file at the line | **Opens your local copy with the lines selected** | Opens the browser |
| Branch link: `https://github.com/O/R/blob/main/path#L42` | Opens the file at the line | Opens the browser | Opens the browser |
| `#123` | Opens PR 123 | Opens PR 123 in VS Code | **Opens PR 123 in the IDE** |
| `jetbrains://idea/navigate/reference?project=R&path=path:41` | Link removed, text kept | — | **Opens the file at line 42** |
| `idea://open?file=/abs/path&line=42` | Link removed, text kept | — | Opens the file, but needs an absolute local path |
| `vscode://file/abs/path:42` | Link removed, text kept | Would open, but never arrives because GitHub removes it | — |
| Relative path: `src/app/math.ts`, `./…`, `/…` | 404: resolved against the PR page URL | Nothing happens | Fails |

`<hash>` is the lowercase hex SHA-256 of the file's path from the repository root, the same hash GitHub uses in its "Files changed" anchors:

```sh
printf '%s' 'src/app/math.ts' | shasum -a 256 | cut -d' ' -f1
```

## Why each tool behaves this way

### GitHub web

GitHub renders the Markdown to HTML and sanitizes it.

- Links with custom schemes such as `vscode://`, `jetbrains://` and `idea://` lose their `href`, so only the link text remains.
- Relative links are kept as written. The browser resolves them against the PR page (`/O/R/pull/1`), so `src/app/math.ts` becomes `/O/R/pull/src/app/math.ts`, which is a 404.

**Absolute github.com links are the only kind that work on the web.**

### VS Code (GitHub Pull Requests extension)

Before the extension shows a description or comment in the PR overview tab, it rewrites two kinds of github.com links so that a click opens the editor:

- **PR diff links.** The extension catches `…/pull/N/files#diff-<hash>` (or `/changes#diff-…`), with an optional `R<line>`, and opens the PR diff for that file with the cursor on the line. This works even when the PR branch is not checked out. It applies only when:
  - `N` is the PR you are reading,
  - the file is one of the PR's changed files,
  - the line is on the new side (`R`, not `L`),
  - the hash is lowercase.
- **Blob permalinks.** The extension catches `…/blob/<40-char sha>/path#L<a>[-L<b>]` and opens the file from the local clone with those lines selected. It applies only when:
  - the SHA is the full 40 characters, not a short SHA or a branch name,
  - there is a `#L` anchor,
  - the repo name matches your clone's remote,
  - the file exists in your working copy.

  The extension opens your working copy, not the file as it was at that SHA, so the line numbers can be off if your copy differs.

Two more rules apply to both kinds of link:

- **The link text must be plain.** `[src/app/math.ts#L42](…)` works. ``[`math.ts`](…)`` does not, because the code formatting stops the rewrite and the link opens the browser.
- **The rewrite only happens in the PR overview tab.** The side-bar view of the active PR doesn't rewrite links.

You can't configure this. The rewrite is always on and has no setting. `githubPullRequests.openPullLinks` (default `true`) only covers links to PRs and issues, which open the PR or issue overview, not a file. `workbench.externalUriOpeners` can only choose among openers that extensions register, and none is registered for `/blob/` links. Making every github.com file link open in the editor would need a small extension that registers an `ExternalUriOpener` for `https://github.com`.

### IntelliJ IDEA (built-in GitHub plugin)

The plugin renders the description and comments itself, in Swing, from the raw Markdown body. It doesn't use GitHub's sanitized HTML.

- Its link handler recognises only `#123`, which opens that PR in the IDE. Every other link goes to the system browser.
- **Because it renders the raw Markdown, `jetbrains://` and `idea://` links stay clickable in IntelliJ**, even though GitHub removes them on the web.

How a `jetbrains://idea/navigate/reference` link behaves:

- It finds the project by name (`project=`) or by its git remote (`origin=`), among open and recent projects.
- It resolves `path` relative to the project.
- **The line number counts from 0**, so line 42 is written `:41`.

No IDE setting, registry key or Marketplace plugin makes github.com links open in the editor. One workaround, read from the code but not tested:

1. Set Settings › Tools › Web Browsers and Preview › Default Browser to a custom path, and point it at a script.
2. The script turns `github.com/O/R/blob/<ref>/<path>#L<n>` into `idea://open?file=<local clone>/<path>&line=<n>`.
3. It passes every other URL on to the normal browser.

## Recommended formats

**Two links per reference, no setup.** The first link works on GitHub and in VS Code, the second in IntelliJ. On the web the second shows as the plain text "IDE".

For a file the PR changes:

```md
[src/app/math.ts#L42](https://github.com/O/R/pull/N/files#diff-<hash>R42) [IDE](jetbrains://idea/navigate/reference?project=R&path=src/app/math.ts:41)
```

For any other file:

```md
[src/app/math.ts#L41-L43](https://github.com/O/R/blob/<40-char sha>/src/app/math.ts#L41-L43) [IDE](jetbrains://idea/navigate/reference?project=R&path=src/app/math.ts:40)
```

**One link, with setup on each IntelliJ machine:** use only the github.com link, and redirect IntelliJ's browser with the script described above.

**Avoid:**
- relative links,
- `vscode://` links,
- branch-name or short-SHA permalinks,
- `L`-side diff anchors,
- code formatting in the link text.

These links are tedious to write by hand, so generate them: from `path:line`, the PR number and the head SHA, compute the hash and print both links.

## How this was tested

A test repository got a PR whose description holds one row for each link format above, all pointing at the same changed line.

- **GitHub web:** checked by reading GitHub's rendered HTML for the description (`Accept: application/vnd.github.html+json`) and where each `href` goes.
- **VS Code and IntelliJ:** checked by reading the code that handles link clicks: the extension's bundled JavaScript, and IntelliJ's open-source GitHub plugin (`intellij-community`, branch `261`).

| Claim | Status |
|---|---|
| GitHub web sanitizing and link resolution | Verified against the rendered HTML |
| VS Code's diff-link and permalink rewrite rules | Verified in the extension's code |
| IntelliJ sends github.com links to the browser | Verified in the plugin's source |
| What each link does when clicked in the IDEs | Not yet confirmed by clicking |
| `jetbrains://` links reaching the IDE through JetBrains' URL handler | Inferred from the code |
| The IntelliJ browser-redirect script | Inferred from the code |
