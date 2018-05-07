## Customizations

### Use different prompt symbol for non-zero exit codes

By default, pure only changes the color of the prompt symbol. You can change this behavior by modifying `PROMPT` after `pure` has been initialized in your `.zshrc`.

`.zshrc`:

```shell
prompt pure
PROMPT='%(?.%F{magenta}△.%F{red}▲)%f '
```

The above change would show a magenta `△` character by default, and a red `▲` when there is a non-zero exit status. This works because `pure` initialised `PROMPT` only once, so you are free to modify it afterwards.

### Show exit code of last command as a separate prompt character

The prompt character still turns red if the last command didn't exit with 0, but adds another magenta `❯` to show that it was the previous command that failed.

Replace:
`PROMPT='%(?.%F{magenta}.%F{red})❯%f '`

With:
`PROMPT='%(?.%F{magenta}.%F{red}❯%F{magenta})❯%f '`


### Show current mode when using vi keybindings

<p align="center">
<img width="590" alt="Prompt screenshot" src="https://dl.dropboxusercontent.com/s/jkco703suin3n12/Screenshot%202013-10-16%2011.41.00.png?token_hash=AAGE5YbFhYNZ8lyoyPNWXVV9PC8W4-iVg4JtYx6QnO35rw&amp;dl=1">
</p>

Add in `prompt_pure_setup()`

```
zstyle ':prezto:module:editor:info:keymap:primary'   format "❯%f"
zstyle ':prezto:module:editor:info:keymap:alternate' format "❮%f"
```

and change the `PROMPT` line to

```
PROMPT='%(?.%F{magenta}.%F{red})${editor_info[keymap]} '
```

_It works using [prezto](https://github.com/sorin-ionescu/prezto), still looking for a generic solution_

#### A generic way of showing current mode in vi mode

Following [this guide](http://dougblack.io/words/zsh-vi-mode.html) I got the mode prompt
without Prezto.

```
VIM_PROMPT="❯"
PROMPT='%(?.%F{magenta}.%F{red})${VIM_PROMPT}%f '

prompt_pure_update_vim_prompt() {
    zle || {
        print "error: pure_update_vim_prompt must be called when zle is active"
        return 1
    }
    VIM_PROMPT=${${KEYMAP/vicmd/❮}/(main|viins)/❯}
    zle .reset-prompt
}

function zle-line-init zle-keymap-select { 
    prompt_pure_update_vim_prompt
}
zle -N zle-line-init
zle -N zle-keymap-select
```

Put all of this code to your `.zshrc` or, if you do not wish to replace your `zle-line-init` and `zle-keymap-select` functions, you can choose to call `prompt_pure_update_vim_prompt` from them.

### Safer symbols

Pure's default symbols are cool, but if you use a limited font such as [Inconsolata](http://www.levien.com/type/myfonts/inconsolata.html) (because hey, it does look good), you'll need to change them. These worked for [me](https://github.com/timdp) on Windows:

```zsh
PURE_PROMPT_SYMBOL='»'
PURE_GIT_DOWN_ARROW='↑'
PURE_GIT_UP_ARROW='↓'
```

### Show system time in prompt

To show the current system time before the prompt symbol like

<p align="center">
<img alt="Screenshot" src="https://cloud.githubusercontent.com/assets/18574468/22292488/cc31a986-e30b-11e6-962e-3d936062fb1e.png">
</p>

Initialize pure with:

```zsh
prompt pure
PROMPT='%F{white}%* '$PROMPT
```
Alternatively you can set `RPROMPT='%F{white}%*'` beforehand.


### Create aliases for really long directory paths

Let's face it, a really long directory path hurts readability and can easily be aliased to something much more meaningful. Pure provides no such functionality, however, Zsh does!

By enabling the Zsh option for named directories (`setopt AUTO_NAME_DIRS`) we can alias directories by assigning them to a variable.

An example `.zshrc` with one aliased directory (`SUPERSECRET`):

```zsh
setopt AUTO_NAME_DIRS
SUPERSECRET=$HOME/a/really/long/path/to/my/SecretProject

prompt pure
```

And here's the result:

```console
~
❯ cd $SUPERSECRET

~SUPERSECRET
❯ pwd
/Users/myuser/a/really/long/path/to/my/SecretProject
```

As a bonus, you can enable cdable variables (`setopt CDABLE_VARS`). This allows us to omit the `$` when `cd`ing into the directory. We can now simply `cd SUPERSECRET`.

### Single line prompt

To display Pure as a single line prompt, add this to your `.zshrc`:

```sh
prompt pure
prompt_newline='%666v'
PROMPT=" $PROMPT"
```

<p align="center">
<img width="300" alt="Single line preview" src="https://cloud.githubusercontent.com/assets/147409/25740894/294b9c20-3191-11e7-947f-b3ac1597f69f.png">
<p align="center">

See [#228](https://github.com/sindresorhus/pure/issues/228).

### Prefix prompt when logged in as root

Add the following to the `root` users `.zshrc`:

```
# For completeness, start by closing the original %F{magenta} with %f.
# The final %f will be added by the PROMPT definition.
PURE_PROMPT_SYMBOL='%f%F{red}#%f %F{magenta}❯'
```

<p align="center">
<img width="300" alt="Root prompt prefix" src="https://user-images.githubusercontent.com/4959702/36287141-069adcdc-1281-11e8-8f1e-3e84b75a2711.png">
<p align="center">

Originally suggested in [#378](https://github.com/sindresorhus/pure/pull/378).

### Show number of jobs in prompt

```
PROMPT='%(1j.[%j] .)%(?.%F{magenta}.%F{red})${PURE_PROMPT_SYMBOL:-❯}%f '
```

We're simply adding `%(1j.[%j] .)%` to the regular pure prompt.

This works because `%(x.true.false)` is a test (just like we're doing with the prompt color `%(?.true.false)`. `%j` is something that expands to the number of jobs and and `%(j.t.f)` tests the number of jobs. With `1j` we are saying that if the number of jobs >= 1, the test is truthy which will produce the truthy value (`[%j] `), otherwise an empty string.

<p align="center">
<img width="300" alt="Number of jobs in prompt" src="https://user-images.githubusercontent.com/147409/39094376-1c91b454-4637-11e8-8506-dfa2ce01bd1c.png">
<p align="center">

### Disable Pure terminal title updates

Pure sets the title in an attempt to provide useful information to the user. However, this might not work for all users. Fortunately, the shell is dynamic, and you can override any function.

```zsh
# First, load Pure.
prompt pure
# Then, replace the set title function with an empty one.
prompt_pure_set_title() {}
```

See: https://github.com/sindresorhus/pure/pull/383.

## Inspired

### [@sapegin](https://github.com/sapegin)’s Bash Prompt

<p align="center">
<img height="400" alt="Prompt screenshot" src="https://raw.github.com/sapegin/dotfiles/dd063f9c30de7d2234e8accdb5272a5cc0a3388b/color/squirrelsong_terminal.png">
</p>

[Bash prompt](https://github.com/sapegin/dotfiles/blob/dd063f9c30de7d2234e8accdb5272a5cc0a3388b/includes/bash_prompt.bash) and [color theme](https://github.com/sapegin/dotfiles/tree/dd063f9c30de7d2234e8accdb5272a5cc0a3388b/color) for Terminal.app.

### [@brandonweiss](https://github.com/brandonweiss)’s Fish Prompt

<p align="center">
<img width="500" alt="Screenshot of Pure.fish" src="https://cloud.githubusercontent.com/assets/4727/9908269/cc5a20d8-5c47-11e5-8cb9-4d45378a60f3.png">
</p>

[Pure.fish](https://github.com/brandonweiss/pure.fish) is a Pure-inspired prompt for [fish shell](http://fishshell.com).

### [@therealklanni](https://github.com/therealklanni)'s Purity fork

<p align="center">
<img width="500" alt="Screenshot of Pure.fish" src="https://github.com/therealklanni/purity/raw/master/screenshot.png">
</p>

[Purity](https://github.com/therealklanni/purity) is my own spin on Pure. It favors a more compact current working directory, important details on the main prompt line, and extra Git indicators (modified, staged, deleted, renamed, unmerged, and untracked items) in addition to the unique features of Pure (namely: the "pull ready" indicator and execution time feedback).

### [@rafaelrinaldi](https://github.com/rafaelrinaldi)'s Fish Prompt

<p align="center">
<img width="590" src="https://raw.githubusercontent.com/rafaelrinaldi/pure/master/screenshot.png">
</p>

[`pure`](https://github.com/rafaelrinaldi/pure) is a direct port of [the original `pure` theme](https://github.com/sindresorhus/pure) to [fish shell](http://fishshell.com).  

It's fast and implements all the features available on the original version, including symbols, colors and indicators (Git repository info, previous command execution time with threshold, and so on).

Although the screenshot shows a light Terminal theme, it also works well with dark themes.

<sup>Free to [open an issue](https://github.com/rafaelrinaldi/pure/issues/new?title=%F0%9F%8D%95) to help me improve the theme.</sup>