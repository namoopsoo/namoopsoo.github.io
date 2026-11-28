---
type: my-blogpost
title: Generalize some logseq to obsidian migration learnings
date: 2026-10-10
---

Generalizing  some of the steps, I took, when migrating my logseq markdown for obsidian.

Two main steps here were just about the fact that logseq treats `#foo-tag` , `[[foo-tag]]` , and `#[[foo-tag]]` interchangeably, but i wanted to take advantage of Obsidian's use of tagging, so I wanted to convert all of my cases to just the square bracketed nodes. 


## tags to nodes

### First ran this sed script , for the simpler bracketed tags like `#[[foo node]]`

```sh
find pages journals -type f -name '*.md' \
  -exec sed -i.bak 's/#\[\[/[[/g' {} +
```

### And for the unbracketed tags, I used python
Originally, I used a simplistic regex to convert my `#foo-tag` to `[[foo-tag]]`, but that I ended up reverting that because I had cases where there were unspaced comments in code and tag artifacts like pull request numbers, `#456` in fenced git outputs that were getting messed up. So I scrapped it. And instead, I used a code-fence stateful approach. 

Added the fenced approach here<sup>[1](#references)</sup>.

But for a logseq vault I had where I didn't have the `#foo-tag` issues within code fences, I still used the simpler stateless style below.

```python
import re
from pathlib import Path
from tqdm import tqdm

root = Path("/path/to/my-graph")

write_changes = True  # Change to True after reviewing the preview.

pattern = re.compile(
    r"""(?<!\S)#([\w/-]+(?:\.[\w/-]+)*)(?=[,;.!?'":]*(?:\s|$))"""
)

for folder in tqdm( ("pages", "journals") ):
    for path in tqdm(sorted((root / folder).rglob("*.md")), leave=False):
        # Preserve existing newline characters.
        with path.open("r", encoding="utf-8", newline="") as f:
            original = f.read()

        converted, count = pattern.subn(r"[[\1]]", original)
        if not count:
            continue

        # print(f"{path.relative_to(root)}: {count} replacements")

        if write_changes:
            with path.open("w", encoding="utf-8", newline="") as f:
                f.write(converted)

```

## TODO other notes 
can add other notes later, 


## References

1. https://github.com/namoopsoo/logseq_utils/blob/main/untagger.py
