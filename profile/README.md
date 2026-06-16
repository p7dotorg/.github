<div align="center">

# p7.org

**Research tooling for the LLM era.**

</div>

---

We build open-source tools that make academic research consumable by AI workflows — fetching, compressing, and indexing papers so language models can actually use them.

<br>

## Projects

### [paper7](https://github.com/p7dotorg/paper7)

arXiv papers as clean Markdown for LLMs. 97% smaller than PDF.

Works as a CLI, MCP server, or Claude Code skill. Supports arXiv, PubMed, DOI, and Semantic Scholar out of the box.

```sh
npx paper7 get 2312.00752
npx paper7 search "retrieval augmented generation" --limit 5
npx paper7 kb ingest 2312.00752 1706.03762
```

### [@p7/sdk](https://github.com/p7dotorg/sdk)

TypeScript SDK for arXiv/PubMed research, built with [Effect v4](https://effect.website). Typed services, no implicit side effects.

<br>

## Philosophy

- **LLM-first** — output optimized for context windows, not human reading
- **Zero bloat** — no heavy dependencies, no auth walls, no subscriptions
- **Composable** — works standalone, in pipelines, or as MCP tools

<br>

---

<div align="center">

Built with TypeScript · [Effect v4](https://effect.website) · arXiv · PubMed · Semantic Scholar

</div>
