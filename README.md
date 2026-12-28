# tree-sitter-pandoc-markdown

[![CI](https://github.com/grammar-grove/tree-sitter-pandoc-markdown/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-pandoc-markdown/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Pandoc Markdown, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [jmbuhr/tree-sitter-pandoc-markdown](https://github.com/jmbuhr/tree-sitter-pandoc-markdown) at commit
`3af19dadd74477952126e8cf5da4149108a632ac`. It holds two grammars, a block grammar in `tree-sitter-pandoc-markdown/`
and an inline grammar in `tree-sitter-pandoc-markdown-inline/`. Both extend the respective grammars of
[tree-sitter-grammars/tree-sitter-markdown](https://github.com/tree-sitter-grammars/tree-sitter-markdown), whose
grammar and scanner files are vendored at commit `b7eba93e6a3e588e259e831416ac11abdaa8616a` (the revision matching
upstream's generated parser).

Upstream history and its copies of the GitHub Flavored Markdown specification examples (CC-BY-SA 4.0) were not carried
over. Upstream changes are applied by hand, never merged; the [polyrepo](https://github.com/grammar-grove/polyrepo)
records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

Upstream extends tree-sitter-markdown's block and inline grammars and enables its GFM-style extensions (metadata
blocks, pipe tables, task lists, strikethrough and LaTeX spans). It does not implement Pandoc-only extensions such as
fenced divs, citations, footnotes, math, superscript or subscript, so those are not parsed as distinct nodes.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parsers and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change the grammar under `tree-sitter-pandoc-markdown/` or `tree-sitter-pandoc-markdown-inline/`, change the vendored
base in the child grammar rather than `grammar/`, and add a case under `test/corpus/` for every fix. Never rewrite
published history: downstream pins commits by SHA.

## License

The grammar, scanner wrappers, helpers under `common/` and corpus tests are [MIT](LICENSE), with the upstream
copyrights of Jannik Buhr and Matthias Deiml retained. Query files under `queries/` include material from
[nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) and are under [Apache-2.0](LICENSE-Apache-2.0)
(nvim-treesitter ships no `NOTICE` file); our changes to them are under MIT.
