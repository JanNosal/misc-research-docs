# misc-research-docs

Short research notes: a question, what was tested, and the answer.

## Structure

Notes are grouped the way domain-driven design groups a system: by domain, then by narrower subdomains, with one file per topic.

```
<domain>/                  a broad area, e.g. github
  README.md                what the domain covers and its subdomains
  <subdomain>/             a narrower area, e.g. pr (pull requests)
    <area>/                an aspect of it, e.g. docs (descriptions and other PR text)
      <topic>.md           one research note
```

Each note starts with the question and the answer, then gives the evidence, the versions tested, and what was verified versus inferred.

## Domains

- [github](github/README.md): GitHub and the tools that work with it.
  - **pr**: pull requests.
    - **docs**: PR descriptions and other PR text.
      - [Links in PR descriptions that open in GitHub, VS Code and IntelliJ](github/pr/docs/description-links.md)
