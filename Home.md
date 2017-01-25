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

![prompt screenshot](https://dl.dropboxusercontent.com/s/u7fnv6ek79v7fg3/Screenshot%202013-10-01%2017.14.57.png?token_hash=AAEDfzElqU6g3hzD1hFlOxiexdVKW-a3KpdRKk7Rwh_g8g&dl=1)

The prompt character still turns red if the last command didn't exit with 0, but adds another magenta ❯ to show that it was the previous command that failed. (psst my colors are different ;) )

replace:
`PROMPT='%(?.%F{magenta}.%F{red})❯%f '`

with:
`PROMPT='%(?.%F{magenta}.%F{red}❯%F{magenta})❯%f '`


### Show current mode when using vi keybindings

![prompt screenshot](https://dl.dropboxusercontent.com/s/jkco703suin3n12/Screenshot%202013-10-16%2011.41.00.png?token_hash=AAGE5YbFhYNZ8lyoyPNWXVV9PC8W4-iVg4JtYx6QnO35rw&dl=1)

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

```bash
PURE_PROMPT_SYMBOL='»'
PURE_GIT_DOWN_ARROW='↑'
PURE_GIT_UP_ARROW='↓'
```

### Show system time in prompt

To show the current system time before the prompt symbol like

![screen shot 2017-01-25 at 14 24 28](https://cloud.githubusercontent.com/assets/18574468/22292488/cc31a986-e30b-11e6-962e-3d936062fb1e.png)

initialize pure with

```bash
prompt pure
PROMPT='%F{white}%* '$PROMPT
```
Alternatively you can set `RPROMPT='%F{white}%*'` beforehand.

## Inspired

### [@sapegin](https://github.com/sapegin)’s Bash Prompt

![prompt screenshot](https://raw.github.com/sapegin/dotfiles/master/color/squirrelsong_terminal.png)

[Bash prompt](https://github.com/sapegin/dotfiles/blob/master/includes/bash_prompt.bash) and [color theme](https://github.com/sapegin/dotfiles/tree/master/color) for Terminal.app.

### [@brandonweiss](https://github.com/brandonweiss)’s Fish Prompt

![Screenshot of Pure.fish](https://cloud.githubusercontent.com/assets/4727/9908269/cc5a20d8-5c47-11e5-8cb9-4d45378a60f3.png)

[Pure.fish](https://github.com/brandonweiss/pure.fish) is a Pure-inspired prompt for [fish shell](http://fishshell.com).

-----

### [@therealklanni](https://github.com/therealklanni)'s Purity fork

![Purity screenshot](https://github.com/therealklanni/purity/raw/master/screenshot.png)

[Purity](https://github.com/therealklanni/purity) is my own spin on Pure. It favors a more compact current working directory, important details on the main prompt line, and extra Git indicators (modified, staged, deleted, renamed, unmerged, and untracked items) in addition to the unique features of Pure (namely: the "pull ready" indicator and execution time feedback).

-----

### [@rafaelrinaldi](https://github.com/rafaelrinaldi)'s Fish Prompt

<img width="572" src="https://raw.githubusercontent.com/rafaelrinaldi/pure/master/screenshot.png">

[`pure`](https://github.com/rafaelrinaldi/pure) is a direct port of [the original `pure` theme](https://github.com/sindresorhus/pure) to [fish shell](http://fishshell.com).  

It's fast and implements all the features available on the original version, including symbols, colors and indicators (Git repository info, previous command execution time with threshold, and so on).

Although the screenshot shows a light Terminal theme, it also works well with dark themes.

<sup>Free to [open an issue](https://github.com/rafaelrinaldi/pure/issues/new?title=%F0%9F%8D%95) to help me improve the theme.</sup>