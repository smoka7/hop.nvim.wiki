# Hop commands

**Hop** ships with a lot of Neovim commands already configured for you to use. Commands start with `Hop` and can have
variations. It is important to understand that not everything **Hop** can do is exposed via commands: only the mostly used
commands have an exported Neovim command. Some features might require you to go through the Lua API instead.

To invoke a **Hop** command, you need to press the <kbd>:</kbd> key, type the **Hop** command, and then press
<kbd>RET</kbd> to execute the command. For instance, to hop to _words_ in the current buffer:

```vim
:HopWord
```

## Command variations

**Hop** commands can have _variations_. A variation is more restricted or more general version of the command without
the variation. For instance, the `HopWord` command can have variations allowing to run that command across all visible
buffers (and not only the current one) or on the portion of text before the cursor.

Not all commands will have the same variations, and not all features of **Hop** are representable via variations. If
you do not find what you want in a command variations, it’s likely that the Lua API can still do it.

There are four command variations, with some of them that can be combined:

- `Hop*BC`: run `Hop*` _before the cursor_.
- `Hop*AC`: run `Hop*` _after the cursor_.
- `Hop*CurrentLine`: run `Hop*` _on the current line only_.
- `Hop*MW`: run `Hop*` _across all visible buffers_.

You will also find combinations, like:

- `Hop*CurrentLineBC`: run `Hop*` both _before the cursor_ and _on the current line only_.
- `Hop*CurrentLineAC`: run `Hop*` both _after the cursor_ and _on the current line only_.

## Command list

As explained in the [Command variations section](#command-variations), some commands have variations. Because they all do the same thing, the
list of commands here does not include the variation commands (you can deduce what they do by reading the variation
section). The total list of commands is then much higher than the list presented here. You get the idea.

- [`HopAnywhere`](#hopanywhere)
- [`HopChar1`](#hopchar1)
- [`HopChar2`](#hopchar2)
- [`HopLine`](#hopline)
- [`HopLineStart`](#hoplinestart)
- [`HopVertical`](#hopvertical)
- [`HopPattern`](#hoppattern)
- [`HopWord`](#hopword)

### `HopAnywhere`

The most powerful command and yet probably the less useful, this command will hint _everything_ in the buffer and will
allow you to jump to them. Because a lot of items will be hinted, that command will most of the time require you to type
several keys before triggering a jump, making that command not so useful to use.

### `HopChar1`

This command prompts you to type one key, and will hint that key in the buffer. This is a very useful command to have
mapped to a quick key as it will allow you to jump to special characters, such as characters not part of keywords or
words, like punctuation, operators, etc. etc.

**Step 1**: press a key.

![hop_char1_step1](https://user-images.githubusercontent.com/506592/176885243-e08e89a6-694a-4677-8a72-4e92728310d8.png)

**Step 2**: press the key sequence to jump to the hint (here, we pressed the <kbd>.</kbd> key).

![hop_char1_step2](https://user-images.githubusercontent.com/506592/176885246-c551a3ff-5680-41c4-b55a-b8bd20e11b11.png)

### `HopChar2`

Prompts you for two keys to type and hint the bigram in the buffer. This is also very useful as most of the place you
want to jump will be quickly identified by only two keys.

> **Bonus**: if you change your mind and decide to type only one key, you don’t have to abort (with <kbd>ESC</kbd>)
> and use `HopChar1`: instead, just press <kbd>RET</kbd>, which will immediately hint the only key you have pressed,
> yielding the same behavior as of `HopChar1`.

**Step 1**: press a key.

**Step 2**: either press another key, or <kbd>RET</kbd> to fallback to `HopChar1`.

![hop_char2_step1](https://user-images.githubusercontent.com/506592/176885250-ac1d8875-ced3-4094-8ff4-f8c34b846fff.png)

**Step 3**: press the key sequence to jump to the hint (here, we pressed the <kbd>lo</kbd> key sequence).

![hop_char2_step2](https://user-images.githubusercontent.com/506592/176885242-823e6c6f-8c0b-4203-b944-15714f76a890.png)

### `HopLine`

A pretty useful command, it will hint the first column of each visible line.

![hop_line_step1](https://user-images.githubusercontent.com/506592/176885252-f102cb15-5841-4d68-a454-c26b0d577de0.png)

### `HopLineStart`

Similar to `HopLine`, the only difference is that it will hint the first non-whitespace character of each line (similar
to the `_` motion).

![hop_line_start_step1](https://user-images.githubusercontent.com/506592/176885230-be674f72-b32e-45bb-8508-95c766017969.png)

### `HopVertical`

Very similar to `HopLine` and `HopLineStart`, the only difference is that `HopVertical` will try to keep the cursor
column position as the same as your current cursor.

If a line is shorter than your cursor column position, its end of line will be used as jump target.

![hop_vertical_step1](https://user-images.githubusercontent.com/506592/177381096-52c4e328-4370-4f7b-b70d-9d20a1c77443.png)

### `HopPattern`

A powerful command that mixes the default Neovim search (`/`) with hinting. This command will prompt you with any kind
of pattern, that you can validate with <kbd>RET</kbd>.

**Step 1**: enter a pattern and press <kbd>RET</kbd> to validate it.

![hop_pattern_step1](https://user-images.githubusercontent.com/506592/176885239-6d88d344-cb2f-46b9-873d-3a20299528c8.png)

**Step 2**: press the key sequence to jump to the hint (here, we typed `local` as pattern).

![hop_pattern_step2](https://user-images.githubusercontent.com/506592/176886243-9196eac5-d380-4f45-8f12-1e155daafb76.png)

### `HopWord`

Probably the most useful command of all, it will hint all _words_ in your buffer. It is really simple and most of the
time will bring your cursor so close to the position you actually want to go to that most of the time, it is easier to
jump close to the position rather than the exact position.

![hop_word_step1](https://user-images.githubusercontent.com/506592/176885253-5f618593-77c5-4843-9101-a9de30f0a022.png)
