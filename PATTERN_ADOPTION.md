# PATTERN_ADOPTION

Starlight plugin for KaTeX math rendering with MDX compatibility:
build-time remark and rehype transforms.

| Pattern | Status | Evidence |
|---|---|---|
| T13 | n/a | AST transform plugin with no runtime or distributed surface (src/remark-escape-braces.ts:41); no canon series applies |

The brace placeholder escape/restore pass is a local syntax transform;
it matches no catalog pattern, so the table carries only this marker.
