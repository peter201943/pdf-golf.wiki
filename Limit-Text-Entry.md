
# Limit Text Entry
- (such as for IP addresses, only allow "0..F" + ".", no spaces
- [How to limit character Input on TextEdit?](https://godotengine.org/qa/41635/how-to-limit-character-input-on-textedit)
  - essentially have something track the global events, as well as what the user should be focused on
  - this allows us to measure what they are typing
- could also validate the textbox on each keystroke, remove offending characters and error the user
- could also have some intermediate script do this:
  - read the user input on each key
  - check if key is allowed
    - add key to textbox only if it is allowed
    - alert user if key is invalid
- **[How to restrict specified input in a TextEdit Box ?](https://www.reddit.com/r/godot/comments/cqozz7/how_to_restrict_specified_input_in_a_textedit_box/)**
  - most elegant solution

