Final project written defense
=============================

* Name: Ali Zhumatayev
* GitHub userid: `AliZhumatayev`
* Project 1: htmd fuzzer (Team 2)
* Project 2: CodeChat Editor YAML front matter support (YAML team 2)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/17)

* File: `fuzzer 2nd team specification/fuzzer-spec.md`

* Line number(s) in the modified file:
  [125-141](https://github.com/crimson-w/htmd/blob/4f4477d1d741b79932945b6af0f40e94130aa0fc/fuzzer%202nd%20team%20specification/fuzzer-spec.md#L125-L141)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                                                                                                                                        |
  | ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
  | 5     | 5        | Restored the generator contract (tiers, attribute and text domains, bounds, malformed class, seed derivation); named the three class/profile combinations behind the 15,000 total; fixed the list snapshot, `code` opacity vs `preformatted_code`, and `Out of Scope` classification. One finding rejected as incorrect. |

Summary: A `gfm` fuzzing case counts only if it contains a GFM construct that
htmd actually translates, a standard pipe table; `del`, `s`, task-list
checkboxes, and captioned tables test only HTML fallback.

Analysis: The fuzzer runs a `gfm` profile so that GFM-only translation paths get
exercised, and the draft required each `gfm` case to contain a GFM-only
construct, listing strikethrough (`del`, `s`) among them. During round 5, I
checked this list against htmd's source: `src/element_handler/` has no handler
for `del` or `s`, so in `Faithful` mode they are emitted as raw HTML and always
round-trip verbatim. Such a case passes without touching any htmd translation
code, while inflating the `gfm` case count and making the coverage numbers look
better than they are. For example, `<p><del>x</del></p>` becomes `<del>x</del>`
in Markdown and is converted back to equivalent HTML, so the case passes even
though no GFM-specific translation code was exercised. I therefore excluded
`del` and `s` from the GFM constructs. The instructor's review applied the same
argument to the two remaining entries: htmd has no handler for checkbox inputs,
and a caption forces the whole table to HTML. The final rule requires at least
one pipe table that htmd translates: no caption, no attributes that force HTML,
and a shape the table handler accepts.

I rejected both keeping the broader list, which is simpler to generate but lets
most `gfm` cases test nothing GFM-specific, and dropping the `gfm` profile,
which would leave table translation untested by fuzzing. Tying the requirement
to the handlers htmd really has keeps every `gfm` case meaningful, while the
fallback constructs still appear as ordinary cases that check HTML preservation,
and parser-only fixtures still verify Markdown strikethrough and task lists in
the pinned pulldown-cmark profile. The cost is a stricter generator: it must
build tables in a shape the table handler accepts, and fewer cases qualify as
`gfm`. I judged this acceptable because a coverage number that counts tests
which exercise nothing is worse than a smaller, honest one.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/166)

* File: `YAML team 2 specification/yaml-spec.md`

* Line number(s) in the modified file:
  [46-66](https://github.com/crimson-w/CodeChat_Editor/blob/14b060cb1a84a64c90f51f732180787d176fe495/YAML%20team%202%20specification/yaml-spec.md#L46-L66)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                                                                                                                                                                                                                          |
  | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 6     | 18       | Checked the spec against the editor code and pulldown-cmark (`Options::all()` already enables YAML metadata blocks; Ammonia removes `<script>`); together with instructor feedback, delegated Markdown to HTML to pulldown-cmark, limited front matter to the start of a document, removed the CRLF, duplicate-attribute, strict Base64, and DOM-traversal rules, and moved test cases to a separate file. |

Summary: Front matter is whatever pulldown-cmark reports as a YAML metadata
block at the start of a Markdown document; the specification defines no
delimiter rules of its own.

Analysis: The draft specification defined its own front matter parser: exact
`---` delimiter lines, BOM handling, LF/CR/CRLF splitting, and a DOM traversal
covering templates, shadow roots, and foreign namespaces. Checking it against
the editor's code showed that `markdown_to_html` already parses with
`Options::all()`, so pulldown-cmark was already recognizing YAML metadata blocks
and its HTML renderer was discarding them: that is why saving deleted front
matter. A second parser would disagree with pulldown-cmark, which accepts a
closing `...` and trailing spaces, rejects an empty block (`---\n---` is two
horizontal rules), and recognizes metadata blocks in the middle of a document.
For example, `---\na\n...` closes a block for pulldown-cmark but not under the
draft's rules, so the draft would treat it as text while the editor reads it as
metadata. Since the editor parses the saved Markdown with pulldown-cmark again,
right after each save and whenever the file is reopened, any disagreement
corrupts the round trip. Following the instructor's advice not to re-describe
what an existing library does, the specification now delegates recognition to
pulldown-cmark, and the Markdown to HTML section shrank from nine rules to one
short section.

The decision also fixed scope: only the first metadata event of a Markdown
document is front matter, matching the convention that metadata appears once, at
the top of a file (Jekyll, Hugo). The rest of the document, and doc blocks in
source files, render with `ENABLE_YAML_STYLE_METADATA_BLOCKS` removed, so a
`---` block in the middle of a document is ordinary Markdown instead of silently
disappearing. I rejected keeping the custom parser because it is longer to
specify, test, and implement and is still bound to drift from pulldown-cmark,
and I rejected accepting metadata blocks anywhere because they have no
conventional meaning there and it is unclear where a block belongs when Markdown
is regenerated. The cost is that the specification depends on pulldown-cmark's
behavior, so a change in that library changes what counts as front matter; the
tests explicitly verify these behaviors, including closing with `...`, handling
an empty block, and handling a metadata block after other text, making changes
in library behavior visible. The instructor's later review pointed out a simpler
mechanism for the same rule: transform the metadata events in a single pass over
pulldown-cmark's event stream, instead of rendering the rest of the document in
a second parse.