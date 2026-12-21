# Release notes

<!-- do not remove -->

## 0.0.14

### Bug Fixes

- Preserve paragraphs in fenced blocks ([#13](https://github.com/AnswerDotAI/mistlefoot/pull/13)), thanks to [@jph00](https://github.com/jph00)


## 0.0.13

### Bugs Squashed

- Make `Document.__init__` re-entrant by saving/restoring `token._root_node` ([#11](https://github.com/AnswerDotAI/mistlefoot/issues/11))


## 0.0.11

### Bugs Squashed

- Fix premature HTML block termination inside fenced code blocks ([#10](https://github.com/AnswerDotAI/mistlefoot/pull/10)), thanks to [@ncoop57](https://github.com/ncoop57)


## 0.0.10

### New Features

- Add LenientHtmlBlock for svg/html blocks with blank lines and/or indented children; and markdown="1" inner parsing ([#8](https://github.com/AnswerDotAI/mistlefoot/issues/8))


## 0.0.8

### Bugs Squashed

- Remove unwanted `reset_tokens` in `__enter__` ([#7](https://github.com/AnswerDotAI/mistlefoot/issues/7))


## 0.0.7

### New Features

- Add thread-safe locking to ExtendedHtmlRenderer via `__enter__`/`__exit__` with reset_tokens ([#6](https://github.com/AnswerDotAI/mistlefoot/issues/6))


## 0.0.5

### New Features

- Add AttrLink and FencedDiv support with attributed links and fenced div blocks ([#5](https://github.com/AnswerDotAI/mistlefoot/issues/5))


## 0.0.4

### Bugs Squashed

- Fix single period rendering ([#4](https://github.com/AnswerDotAI/mistlefoot/issues/4))


## 0.0.3

### Bugs Squashed

- Rename AutoLink.url to target to avoid conflict breaking angle bracket links ([#3](https://github.com/AnswerDotAI/mistlefoot/issues/3))


## 0.0.2

### Bugs Squashed

- Pass args/kwargs into super init ([#1](https://github.com/AnswerDotAI/mistlefoot/pull/1)), thanks to [@curtis-allan](https://github.com/curtis-allan)


## 0.0.1

- init release
