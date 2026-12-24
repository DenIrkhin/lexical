---
'@lexical/text': patch
---

[fix] Text inserted at a comment's edge that becomes a hashtag or another text entity no longer takes the comment when an entity without NodeState turns back into text in the same paragraph and update

Verify: with a comment on `see` only in `#x see`, turn `#x` into `x` and add ` #tag` after `see` in one update; `#tag` is not commented. If the entity that turns back into text holds NodeState of its own, such as another comment, nothing changes.
