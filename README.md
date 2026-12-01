# misc-research-docs

Short research notes: a question, what was tested, and the answer.

## Structure

Notes are grouped the way domain-driven design groups a system: by domain, then by subdomain, with one file per topic.

```
<domain>/                  a broad area, e.g. developer-experience
  README.md                what the domain covers and its subdomains
  <subdomain>/             a narrower area inside it, e.g. code-review
    <topic>.md             one research note
```

Each note starts with the question and the answer, then gives the evidence, the versions tested, and what was verified versus inferred.

## Domains

- [developer-experience](developer-experience/README.md): tools and workflows developers use day to day.
  - [code-review](developer-experience/code-review/): pull requests and reviewing them.
    - [Links in PR descriptions that open in GitHub, VS Code and IntelliJ](developer-experience/code-review/pr-description-links.md)
