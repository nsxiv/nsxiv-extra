# window-drag

This patch makes it possible to move window by dragging with the mouse.

Important: you must add a mouse button binding for `g_drag_window` in `config.h`:

```
static const button_t buttons_img[] = {
	/* modifiers    button            function              argument */
	{ 0,            1,                g_drag_window,        None },
	...

static const button_t buttons_tns[] = {
	/* modifiers    button            function              argument */
	{ 0,            1,                g_drag_window,        None },
```

(Or regenerate it by `make config.h` if you don't mind losing the existing one)

Now you can drag the window like in mpv. Note that if you click the left or
right 1/3 of the window in image mode it switches to prev/next image as in the
default `i_cursor_navigate` command.

Note: your window manager must support `_NET_WM_MOVERESIZE` for this to work.

## Authors

* sj2tpgk <sj2tpgk at noreply dot codeberg dot org>
