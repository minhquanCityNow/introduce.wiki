### Settings - User
`References -> Settings - User`
```yml
{
  "auto_complete": true,
  "bold_folder_labels": true,
  "caret_style": "phase",
  "close_windows_when_empty": true,
  "draw_white_space": "all",
  "find_selected_text": true,
  "fold_buttons": false,
  "font_size": 13,
  "highlight_line": true,
  "highlight_modified_tabs": true,
  "ignored_packages":
  [
  ],
  "line_padding_bottom": 1,
  "line_padding_top": 1,
  "scroll_past_end": true,
  "tab_completion": false,
  "tab_size": 2,
  "translate_tabs_to_spaces": true,
  "trim_automatic_white_space": true,
  "trim_trailing_white_space_on_save": true,
  "update_check": false,
  "vintage_start_in_command_mode": false,
  "word_wrap": true
}
```
`References -> Key bindings - User`
```yml
[
  { "keys": ["f12"], "command": "reindent"},
  { "keys": ["ctrl+shift+t"], "command": "delete_trailing_spaces" },
  { "keys": ["ctrl+shift+a"], "command": "toggle_side_bar" },
  { "keys": ["ctrl+1"], "command": "toggle_setting", "args": {"setting": "gutter"} }
]
```