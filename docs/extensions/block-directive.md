---
title: Block directives
draft: true
extensions: [block-directive, block-directive-require-name]
---

```````````````````````````````` example -e block-directive
:::warning
A paragraph.

- item one
- item two
:::
.
<div class="warning">
<p>A paragraph.</p>
<ul>
<li>item one</li>
<li>item two</li>
</ul>
</div>
````````````````````````````````

```````````````````````````````` example -e block-directive
:::foo bar
Paragraph 1

Paragraph 2
:::
.
<div class="foo bar">
<p>Paragraph 1</p>
<p>Paragraph 2</p>
</div>
````````````````````````````````

```````````````````````````````` example -e block-directive
:::foo Day 1: arrival at 10:30
Paragraph
:::
.
<div class="foo Day 1: arrival at 10:30">
<p>Paragraph</p>
</div>
````````````````````````````````

```````````````````````````````` example -e block-directive
:::foo bar
> a
:::
.
<div class="foo bar">
<blockquote>
<p>a</p>
</blockquote>
</div>
````````````````````````````````

```````````````````````````````` example -e block-directive
> :::foo bar
> a
> :::
.
<blockquote>
<div class="foo bar">
<p>a</p>
</div>
</blockquote>
````````````````````````````````

```````````````````````````````` example -e block-directive
- item one

  :::foo bar
  Paragraph 1

  Paragraph 2
  :::
- item two
.
<ul>
<li>
<p>item one</p>
<div class="foo bar">
<p>Paragraph 1</p>
<p>Paragraph 2</p>
</div>
</li>
<li>
<p>item two</p>
</li>
</ul>
````````````````````````````````

```````````````````````````````` example -e block-directive
::::outer
:::inner
Paragraph
:::
::::
.
<div class="outer">
<div class="inner">
<p>Paragraph</p>
</div>
</div>
````````````````````````````````

## Requiring a name

`block-directive-require-name` needs `block-directive`.  With it, a directive opens only on three or more colons followed, after optional spaces or tabs, by an ASCII letter:

```````````````````````````````` example -e block-directive -e block-directive-require-name
::: note
A paragraph.
:::
.
<div class="note">
<p>A paragraph.</p>
</div>
````````````````````````````````

A run of colons that closes nothing stays text, instead of opening a directive that runs to the end of its parent:

```````````````````````````````` example -e block-directive -e block-directive-require-name
A paragraph.

:::

Another paragraph.
.
<p>A paragraph.</p>
<p>:::</p>
<p>Another paragraph.</p>
````````````````````````````````

So does an opening line without a name, such as attributes alone:

```````````````````````````````` example -e block-directive -e block-directive-require-name
::: {.warning}

A paragraph.
.
<p>::: {.warning}</p>
<p>A paragraph.</p>
````````````````````````````````
