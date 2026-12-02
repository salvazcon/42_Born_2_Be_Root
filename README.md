from dataclasses import dataclass, field

@dataclass
class FunctionWidgets:
    """ Widgets of a Function window (None while the window is closed)"""
    popup: tk.Toplevel = None
    popup_open: bool = False
    status_text: tk.Text = None
    function_id_text_gui: tk.Text = None
    condition: tk.Label = None
    msg_emission_panel: "MessageEmissionPanel" = None
    rx_msg_displayer: "MessageDisplayer" = None


@dataclass
class FunctionHistory:
    """ rx/tx messages of a Function: keeps the last MAX_HISTORY, the oldest one is dropped on its own"""
    rx: deque = field(default_factory=lambda: deque(maxlen=MAX_HISTORY))
    tx: deque = field(default_factory=lambda: deque(maxlen=MAX_HISTORY))



        widgets = self._function_widgets.get(name) or FunctionWidgets()
        history = self._function_histories.get(name) or FunctionHistory()

        if event.kind == "rx_msg":
            self._seen_fids.add(event.payload.header.function_id)
            history.rx.append(event.payload)
            if widgets.rx_msg_displayer:
                widgets.rx_msg_displayer.process_data(event.payload)
