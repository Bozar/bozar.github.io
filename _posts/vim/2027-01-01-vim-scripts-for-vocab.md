---
title: "Vim scripts for `vocab`, a CLI program"
date: 2027-01-01
tags: [vim-en]
---

## `vocab`'s input files

[`vocab`](https://github.com/Bozar/vocabulary-builder/releases) is a CLI program for memorizing words and sheet music. It accepts three types of text files as inputs. Each of them is composed of lines defined below.

- Vocabulary test: `{WORD}	{SENTENCE}	[COMMENT]`
- Sheet music: `{PHRASE_TITLE}	{SHEET}	[COMMENT]`
- Word collector: `{WORD}`

Note that `vocabulary test` and `sheet music` share the same structure: two or three columns separated by `tabs`. The first two are required and the third is optional. Therefore from Vim's view, there are only two types of files:

- Vocabulary test: `{HEAD}	{BODY}`
- Word collector: `{BODY}`

Next I'll show the reader two Vim 9 scripts ([`autoload/vocab.vim`](https://github.com/Bozar/my-vimrc/blob/main/autoload/vocab.vim) and [`autoload/word_collector.vim`](https://github.com/Bozar/my-vimrc/blob/main/autoload/word_collector.vim)) to speed up editing text files in a GUI. Beware that these two scripts don't work out of the box. You need to:

- Add a modeline to a text file, which defines a custom file type.
- Bind key inputs to autoload functions (e.g. [`ftplugin/vocab.vim`](https://github.com/Bozar/my-vimrc/blob/main/ftplugin/vocab.vim) and [`ftplugin/word_collector.vim`](https://github.com/Bozar/my-vimrc/blob/main/ftplugin/word_collector.vim)).
- Add optional syntax highlights (e.g. [`syntax/vocab.vim`](https://github.com/Bozar/my-vimrc/blob/main/syntax/vocab.vim)).

This article intentionally ignores snippets outside `autoload/`, so as to give you the most possible freedom in implementation. There is also a subtle difference between the scripts shown here and the ones hosted on GitHub. I'll explain the reason later.

## Word collector

Let's start from a `word collector` file, because its structure is simpler. How to press one key to insert a word from the system clipboard as the second line of the file? The first line in the file is a modeline (`# vim: ft=word_collector:`).

``````````
vim9script

export def AddWord(word: string): void
	execute ':1s/$/\r' .. word .. '/'
enddef
``````````

It works. But soon I find out that I'd prefer to trim spaces around the `word`, and turn it into lowercase, so that `vocab {FILE_NAME} -c` can easily tell if two `words` are the same. Therefore the `word` needs to be preprocessed: `tolower(trim(word))`.

Two edge cases emerge from daily use.

- What to do when the system clipboard is empty?
- What to do when the `word` contains a linebreak or a special character (`/`, `\`, `~` or `&`)?

Here comes the final version.

- Do nothing if the system clipboard is empty.
- Remove linebreaks.
- Keep special characters as is.

``````````
vim9script

export def AddWord(word: string): void
	# `:h /\%x`
	# [GEMINI] In Vim, `^@` represents the ASCII NUL character (hex `0x00`,
	# decimal `0`).
	const WD: string = escape(
		substitute(tolower(trim(word)), '\%x00', '', 'g'), '/\~&'
	)
	if WD ==# ''
		return
	endif
	execute ':1s/$/\r' .. WD .. '/'
enddef
``````````

## Vocabulary test

There are three frequent edits for a `vocabulary test` file.

- Add two `tabs` to the end of a line (`FormatWord()`).
- Copy `{HEAD}` in the first column to the system clipboard (`CopyWord()`).
- Replace `{BODY}` with text in the system clipboard (`PasteLine()`).

Note that in `CopyWord()`, leading marks (`#`) before `{HEAD}` are stripped. And there are two types of column separators: `tab` and `->`.

``````````
vim9script

export def FormatWord(ln_begin: number, ln_end: number): void
	const RANGE: string = ':' .. ln_begin .. ',' .. ln_end
	execute RANGE .. 's/$/\t\t/e'
enddef

const PAT_WORD: string = '\v^#* *(.{-})(\t|-\>).*$'

export def CopyWord(): void
	@* = substitute(getline('.'), PAT_WORD, '\1', '')
enddef

export def PasteLine(line: string): void
	const TEXT: string = escape(
		substitute(trim(line), '\%x00', '', 'g'), '/\~&'
	)
	execute ':s/\v\t[^\t]*/' .. '\t' .. TEXT .. '/e'
enddef
``````````

Sometimes I need to edit `{BODY}` manually. It takes four keystrokes to reach the first character of the second column: `^f	l`. Not bad. But I want a birdie with one stroke.

``````````
vim9script

const PAT_SEPARATOR: string = '\v(\t|-\>)\zs.'

export def MoveCursor(): void
	const SAV_POS: list<number> = getpos('.')
	execute 'normal! 0'
	if search(PAT_SEPARATOR, 'ce', line('.')) ># 0
		return
	endif
	setpos('.', SAV_POS)
enddef
``````````

The last use case is not so common -- I'd like to keep a two-column line in a `vocabulary test` file, but not select it in a test. My solution is to substitute `tabs` with an alternative column separator (`->`). The substitution can also be reversed.

``````````
vim9script

const ALT_SEPARATOR: string = '->'

export def SwitchSeparator(ln_begin: number, ln_end: number): void
	const SAV_POS: list<number> = getpos('.')
	execute ':' .. ln_begin
	execute 'normal! 0'
	const RANGE: string = ':' .. ln_begin .. ',' .. ln_end
	if search('\t', 'c', ln_end) ># 0
		execute RANGE .. 's/' .. '\t/' .. ALT_SEPARATOR .. '/g'
	elseif search(ALT_SEPARATOR, 'c', ln_end) ># 0
		execute RANGE .. 's/' .. ALT_SEPARATOR .. '/' .. '\t' .. '/g'
	endif
	setpos('.', SAV_POS)
enddef
``````````

In my GitHub repo, `MoveCursor()` and `SwitchSeparator()` call functions from [`autoload/state.vim`](https://github.com/Bozar/my-vimrc/blob/main/autoload/state.vim). `state.vim` saves and loads editor state, including but not limited to cursor position, which is outside the scope of this article.
