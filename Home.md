## Customizations


### Show exit code of last command as a separate prompt character

![prompt screenshot](https://dl.dropboxusercontent.com/s/u7fnv6ek79v7fg3/Screenshot%202013-10-01%2017.14.57.png?token_hash=AAEDfzElqU6g3hzD1hFlOxiexdVKW-a3KpdRKk7Rwh_g8g&dl=1)

The prompt character still turns red if the last command didn't exit with 0, but adds another magenta ❯ to show that it was the previous command that failed. (psst my colors are different ;) )

replace:
```PROMPT='%(?.%F{magenta}.%F{red})❯%f '```

with:
```PROMPT='%(?.%F{magenta}.%F{red}❯%F{magenta})❯%f '```


## Inspired


### [@sapegin](https://github.com/sapegin)’s Bash Prompt

![prompt screenshot](https://raw.github.com/sapegin/dotfiles/master/color/squirrelsong_terminal.png)

[Bash prompt](https://github.com/sapegin/dotfiles/blob/master/includes/bash_prompt.bash) and [color theme](https://github.com/sapegin/dotfiles/tree/master/color) for Terminal.app.