Scenario list/auto play, raw_bytes scenarios and several fixes

- Scenarios: "Open scenario" window with folder list, Previous/Next and
  auto play (seconds, pause/continue); inline raw_bytes instead of
  reference files; summary of the configured values on apply
- Msg config: range check for every field (field_limits), c_char arrays,
  Value String red on a failed Fill in, safe close if the window failed
- Manual send: one block with function, FID, destination, values and bytes;
  all UDP sends through _send_udp
- Editor: Ctrl+S/Z/Y bound the same way, "Nothing to save"
- Shortcuts Ctrl+Q/W/E/R global (bind_all); Restart shortcut removed
  from Function windows
- DEBUG_SUBSCRIBE_LISTS per Function when IGNORE_HANDSHAKE
- No duplicated logs from the GUI copy of a running Function
- Ctrl+C: retry stop_event.set() on InterruptedError (Windows)
- ttk.Spinbox with visible arrows in dark mode
- Removed unused code (FunctionEvent name, show_limit, _rank,
  unused methods/imports)
