# Features

Dott is packed with features designed to make managing your dotfiles and running commands effortless. This document provides detailed information about each feature.

## Core Features

### 1. Beautiful Terminal User Interface

Dott provides an elegant, minimalist TUI built with [ratatui](https://github.com/ratatui-org/ratatui):

- **Clean design**: Cyan-accented interface with clear visual hierarchy
- **Centered layout**: Logo and menu centered for visual appeal
- **Responsive**: Adapts to different terminal sizes
- **ANSI color support**: Works in any modern terminal

### 2. Vim-Style Keyboard Navigation

Navigate efficiently with familiar vim keybindings:

- `j` / `k` for down/up navigation
- Also supports arrow keys for universal access
- Fast, keyboard-only operation
- No mouse required

### 3. Customizable Menu System

Create personalized menus for your workflow:

- **Unlimited menu items**: Add as many as you need
- **Command execution**: Run any shell command or script
- **Arguments support**: Pass arguments to commands
- **Built-in commands**: Special commands for common tasks
- **Live preview**: See what command will run before executing

### 4. Logo Customization

Three logo display options:

#### Default ASCII Logo
Beautiful built-in dott ASCII art:
```
    ;'*¨'`·- .,  ‘                   , ·. ,.-·~·.,   ‘             ,  . .,  °             ,  . .,  °    
    \`:·-,. ,   '` ·.  '            /  ·'´,.-·-.,   `,'‚       ;'´    ,   ., _';\'     ;'´    ,   ., _';\'  
     '\:/   ;\:'`:·,  '`·, '        /  .'´\:::::::'\   '\ °     \:´¨¯:;'   `;::'\:'\    \:´¨¯:;'   `;::'\:'\ 
      ;   ;'::\;::::';   ;\     ,·'  ,'::::\:;:-·-:';  ';\‚       \::::;   ,'::_'\;'      \::::;   ,'::_'\;' 
      ;  ,':::;  `·:;;  ,':'\'  ;.   ';:::;´       ,'  ,':'\‚          ,'  ,'::;'  ‘            ,'  ,'::;'  ‘   
     ;   ;:::;    ,·' ,·':::;   ';   ;::;       ,'´ .'´\::';‚         ;  ;:::;  °            ;  ;:::;  °   
     ;  ;:::;'  ,.'´,·´:::::;   ';   ':;:   ,.·´,.·´::::\;'°         ;  ;::;'  ‘             ;  ;::;'  ‘    
    ':,·:;::-·´,.·´\:::::;´'     \·,   `*´,.·'´::::::;·´            ;  ;::;'‚               ;  ;::;'‚      
     \::;. -·´:::::;\;·´         \\:¯::\:::::::;:·´               ',.'\::;'‚               ',.'\::;'‚      
      \;'\::::::::;·´'             `\:::::\;::·'´  °                 \::\:;'‚                \::\:;'‚      
         `\;::-·´                     ¯                             \;:'      ‘             \;:'      ‘  
                                       ‘                               °                      °         
```

#### Custom ASCII Logo
- Use your own ASCII art
- Load from any text file
- Perfect for personal branding
- See [Customization Guide](https://github.com/commended/dott/wiki/customization) for details

#### Image Logo (Experimental)
- Display PNG/JPEG images
- Uses Kitty graphics protocol
- Requires compatible terminal
- Displayed before TUI launch

### 5. Terminal Color Display

Visualize your terminal color scheme:

#### Circles Display
Shows 8 colors in a row using circle symbols (●):
```
● ● ● ● ● ● ● ●
```

#### Squares Display
Shows colors in 2 rows using square symbols (■):
```
■ ■ ■ ■
■ ■ ■ ■
```

Colors displayed:
- Black, Red, Green, Yellow
- Blue, Magenta, Cyan, White

### 6. Real-Time Clock

Optional live clock display:

- **Live updates**: Updates in real-time
- **24-hour format**: HH:MM:SS display
- **Configurable position**: Currently supports bottom position
- **Minimal overhead**: Updates every 100ms

### 7. Shell Auto-Detection

Intelligent shell configuration management:

Automatically detects and opens the correct config file for:
- **bash** → `~/.bashrc`
- **zsh** → `~/.zshrc`
- **fish** → `~/.config/fish/config.fish`
- **ksh** → `~/.kshrc`
- **tcsh** → `~/.tcshrc`

Falls back to `~/.bashrc` if shell is unknown.

### 8. Path Expansion

Automatic tilde (`~`) expansion:

- Works in all file paths
- Expands to `$HOME` directory
- Simplifies configuration
- Platform-independent

Example:
```toml
args = ["~/.config"]  # Becomes /home/user/.config
```

### 9. Interactive Command Support

Full support for interactive commands:

- Terminal control released during command execution
- Supports interactive tools like:
  - Text editors (nvim, vim, nano)
  - File managers (yazi, ranger, nnn)
  - System monitors (htop, btop)
  - Git tools (lazygit, tig)
  - Any interactive CLI tool

### 10. Command Preview

See what will execute before you run it:

```
> View Dotfiles

Command: yazi ~/.config
```

Benefits:
- Verify correct command
- Learn command syntax
- Debug configuration issues
- Educational for new users