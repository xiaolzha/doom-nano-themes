# Doom N Λ N O Themes

This package contains an attempt to replicate [N Λ N O
Theme](https://github.com/rougier/nano-theme) using Doom themes framework.
Hence, it can work properly when using Doom Emacs.

## Installation

In Doom Emacs, add this recipe to `packages.el`.

```emacs-lisp
(package! doom-nano-themes
  :recipe (:host github :repo "xiaolzha/doom-nano-themes" :files ("*-theme.el")))
```

Set `doom-theme` in `config.el` to either `doom-nano-light` or `doom-nano-dark`.

```emacs-lisp
(setq doom-theme 'doom-nano-light)
```

Run `doom sync` and restart Emacs. Both variants will also appear in `M-x load-theme`.

For a manual Doom installation, copy the theme files into `$DOOMDIR/themes/` and
use the same `doom-theme` setting. In plain Emacs, install
[`doom-themes`](https://github.com/doomemacs/themes), put the Nano theme files in
`custom-theme-directory`, and load a variant with `M-x load-theme`.

## Screenshot

### Light theme

![Screenshot-Light](./screenshots/screenshot_light.png)

### Dark theme

![Screenshot-Dark](./screenshots/screenshot_dark.png)
