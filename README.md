import tkinter as tk
from pathlib import Path
from tkinter import ttk, filedialog, messagebox
from Constants import *
from Widgets import *
from Function import Function, MessageBody, Message
from ATI import send_display_button
from ATISequence import load_sequence, SequencePlayer, SequenceError
from MessageViewer import MessageViewer
from MessageDisplayer import MessageDisplayer
from Theme import THEME


def create_message_viewer(master: tk.Misc, msgs_list: list[Message], displayer_name: str,
                          fid_names: callable = None, bd: int = 2) -> tk.Frame:
    """ The message viewer chosen with USE_NEW_MSG_VIEWER (both have process_data() and history())"""
    if USE_NEW_MSG_VIEWER:
        return MessageViewer(master, msgs_list=msgs_list, displayer_name=displayer_name, fid_names=fid_names, bd=bd)
    return MessageDisplayer(master, msgs_list=msgs_list, displayer_name=displayer_name, bd=bd)


class DisplayButtonsPopup(tk.Toplevel):
    """ 3ATI display buttons (from Keyboard_3ATI.py): each button sends an ATI_stHMI_I with its Pressed[i] = True"""

    # button -> (row, column), around the display: 0-3 right, 4-5 bottom, 6-9 left
    _LAYOUT = {0: (0, 6), 1: (1, 6), 2: (2, 6), 3: (3, 6),
               4: (4, 4), 5: (4, 2),
               6: (3, 0), 7: (2, 0), 8: (1, 0), 9: (0, 0)}

    _FLASH_MS = 150  # how long a button looks pressed when a sequence presses it

    def __init__(self, master: tk.Misc):
        super().__init__(master)
        self.title("3ATI Display Buttons")
        self.iconbitmap(PATH_TO_ICON)
        self.resizable(False, False)
        self.protocol("WM_DELETE_WINDOW", self._on_close)
        self._buttons: dict[int, ttk.Button] = {}
        self._sequence = None
        self._player: SequencePlayer = None

        frame = tk.LabelFrame(self, text="Display Buttons", font="Verdana 8 bold", bd=2)
        frame.grid(row=0, column=0, padx=10, pady=10)

        for button, (row, column) in self._LAYOUT.items():
            btn = ttk.Button(frame, text="-", width=4, command=lambda b=button: self._press(b))
            btn.grid(row=row, column=column, padx=10, pady=10)
            self._buttons[button] = btn
        for column in range(1, 6):
            frame.columnconfigure(column, minsize=40)
        tk.Label(frame, text=f"3ATI\n{ATI_DST_IP}:{ATI_DST_PORT}", fg=COLOR_GRAY).grid(
            row=1, column=1, rowspan=2, columnspan=5)

        self._build_sequence_controls()
        self.columnconfigure(0, weight=1)  # the frames use the window width (the buttons stay centred)
        self.update_idletasks()
        width = max(master.winfo_width(), self.winfo_reqwidth())  # as wide as the main window (never cut)
        self.geometry(f"{width}x{self.winfo_reqheight()}")
        place_window(self, *ATI_WINDOW_POS)

    def _build_sequence_controls(self):
        frame = tk.LabelFrame(self, text="Sequence", font="Verdana 8 bold", bd=2)
        frame.grid(row=1, column=0, sticky="ew", padx=10, pady=(0, 10))
        frame.columnconfigure(1, weight=1)

        ttk.Button(frame, text="Load sequence", width=15, command=self._load_sequence).grid(
            row=0, column=0, padx=5, pady=5)
        self._seq_name = tk.Label(frame, text="No sequence loaded", anchor="w")
        self._seq_name.grid(row=0, column=1, sticky="ew", padx=5)
        self._run_button = ttk.Button(frame, text="Run", width=10, command=self._toggle_sequence, state="disabled")
        self._run_button.grid(row=1, column=0, padx=5, pady=5)
        self._seq_progress = tk.Label(frame, text="", anchor="w", fg=COLOR_GRAY)
        self._seq_progress.grid(row=1, column=1, sticky="ew", padx=5)

    def _press(self, button: int, flash: bool = False):
        if flash:  # pressed by a sequence: show which one
            btn = self._buttons[button]
            btn.state(["pressed"])
            self.after(self._FLASH_MS, lambda: btn.winfo_exists() and btn.state(["!pressed"]))
        try:
            datagram = send_display_button(button)
            print(f"[INFO] 3ATI: display button {button} pressed ({datagram.hex(' ')})")
        except OSError as e:
            print(f"[ERROR] 3ATI: could not send display button {button}: {e}")

    # --- Sequences ---
    def _load_sequence(self):
        if self._player and self._player.running:
            self._player.stop()
        path = filedialog.askopenfilename(
            parent=self, title="Load 3ATI sequence", initialdir=SCENARIO_DIR,
            filetypes=[("3ATI sequence", "*.json *.yaml *.yml"), ("All files", "*.*")],
        )
        if not path:
            return
        try:
            self._sequence = load_sequence(path)
        except SequenceError as e:
            print(f"[ERROR] 3ATI sequence: {e}")
            messagebox.showerror("3ATI sequence error", str(e), parent=self)
            return
        seq = self._sequence
        self._player = SequencePlayer(self, seq, press=lambda b: self._press(b, flash=True),
                                      on_step=self._on_sequence_step, on_finish=self._on_sequence_finish)
        self._seq_name.config(text=seq.name)
        self._seq_progress.config(text=f"{seq.presses} presses, {seq.duration_ms / 1000:.1f} s")
        self._run_button.config(text="Run", state="normal")
        print(f"[INFO] 3ATI sequence '{seq.name}' loaded: {seq.presses} presses, {seq.duration_ms / 1000:.1f} s")

    def _toggle_sequence(self):
        if self._player.running:
            self._player.stop()
        else:
            self._run_button.config(text="Stop")
            print(f"[INFO] 3ATI sequence '{self._sequence.name}' started")
            self._player.start()

    def _on_sequence_step(self, index: int, total: int, step):
        action = f"button {step.button}" if step.button is not None else "pause"
        self._seq_progress.config(text=f"Step {index}/{total}: {action}")

    def _on_sequence_finish(self, completed: bool):
        if not self.winfo_exists():
            return
        self._run_button.config(text="Run")
        self._seq_progress.config(text="Finished" if completed else "Stopped")
        print(f"[INFO] 3ATI sequence '{self._sequence.name}' {'finished' if completed else 'stopped'}")

    def _on_close(self):
        if self._player and self._player.running:
            self._player.stop()
        self.destroy()


class MessageEmissionPanel(tk.Frame):
    """Custom widget containing all the message emission logic.

    This class allows runtime modification of point-to-point and multicast message values, addition/removal of multicast
    messages and the option to open a pop-up displaying sent messages.

    Attributes:
        _sent_msgs_history (list[Message]): starting list of previously sent messages.
        _sent_msg_displayer (MessageViewer): message viewer of the sent messages pop-up window
            #! will change after development of new Message visualization system
        _is_sent_msgs_popup_open (bool): variable keeping track of whether the sent messages pop-up window is open
        _mcast_msgs (MessagesConfigFrame): widget containing all multicast messages
        _tcp_msgs (MessagesConfigFrame): widget containing all tcp messages

    """


    def __init__(self, master, function_msgs: list[MessageBody], sent_msgs_history: list[Message], callbacks: MsgConfigCallbacks):
        """ Initialize the MessageEmissionPanel

        Args:
            function_msgs (list[MessageBody]): list of MessageBody to build the two MessagesConfigFrames
            sent_msgs_history (list[Message]): previously sent messages
            callbacks (MsgConfigCallbacks): callbacks forwarded to the MessagesConfigFrames
        """
        super().__init__(master)
        # Attributes
        self._sent_msgs_history: list[Message] = sent_msgs_history
        self._sent_msg_displayer: MessageViewer | MessageDisplayer = None
        self._fid_names: callable = callbacks.fid_names
        self._is_sent_msgs_popup_open: bool = False

        # Base grid creation
        base_grid = tk.LabelFrame(self, bd=2, text="Tx Messages", font="Verdana 8 bold")
        base_grid.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)

        # MessagesConfigFrames
        self._mcast_msgs = MessagesConfigFrame(master=base_grid, max_msgs_per_page=6, bd=0, text="Multicast", callbacks=callbacks)
        self._mcast_msgs.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)

        ttk.Separator(base_grid, orient=tk.HORIZONTAL).grid(row=1, column=0, sticky="ew", padx=5, pady=5)

        self._tcp_msgs = MessagesConfigFrame(master=base_grid, max_msgs_per_page=3, bd=0, text="Point-to-Point", mcast=False, callbacks=callbacks)
        self._tcp_msgs.grid(row=2, column=0, sticky="nsew", padx=5, pady=5)

        starting_mcast = []
        tcp_its = {}  # TCP iterations already configured in the Function (e.g. by a scenario)
        for msg in function_msgs:
            if msg[0].RATE_HZ is not None:
                self._mcast_msgs.add_msg(msg[0], iterations=msg)
                starting_mcast.append(type(msg[0]).__name__)
            else:
                tcp_its[type(msg[0]).__name__] = msg

        for tcp_cls in (v for v in MSG_CLS_REGISTRY.values() if v.RATE_HZ is None):
            its = tcp_its.get(tcp_cls.__name__)
            self._tcp_msgs.add_msg(its[0] if its else tcp_cls(), iterations=its)

        ttk.Separator(base_grid, orient=tk.HORIZONTAL).grid(row=3, column=0, sticky="nsew", padx=5, pady=5)

        # Bottom grid
        bottom_grid = tk.LabelFrame(base_grid, bd=0)
        bottom_grid.grid(row=4, column=0, sticky="nsew", padx=5, pady=5)

        select_grid = tk.LabelFrame(bottom_grid, bd=0)
        select_grid.grid(row=0, column=0, sticky="nsew", padx=5)

        tk.Label(select_grid, text="Select mcast messages:", justify="left", anchor="center").grid(row=0, column=0, sticky="nsew", padx=(10, 0), pady=(10, 0))
        mcast_selection = MultiSelectDropdown(
            select_grid, sorted(v.__name__ for v in MSG_CLS_REGISTRY.values() if v.RATE_HZ is not None),
            must_have_one=True, first_must_be=False, width=1, start_checked=False,
            starting_options=starting_mcast, on_select=lambda e: self._mcast_msgs.update_selection(e)
        )
        mcast_selection.grid(row=0, column=1, sticky="nsew", padx=5,  pady=(10, 0))

        button_close_popups_msg = ttk.Button(bottom_grid, text="Close all \n(Config Popups)", style="Center.TButton", command=self.close_all_popups, width=15)
        button_close_popups_msg.grid(row=0, column=2, sticky="nsew", padx=5, pady=(5, 10))

        button_sent_msg = ttk.Button(bottom_grid, text="Open sent \nmessages history", style="Center.TButton", command=self._sent_msgs_popup, width=15)
        button_sent_msg.grid(row=0, column=3, sticky="nsew", padx=5, pady=(5, 10))


    def _sent_msgs_popup(self):
        """ Opens (or lifts, if it was previously open) the pop-up window for sent messages"""

        def _on_close():
            self._is_sent_msgs_popup_open = False
            self._sent_msg_displayer = None
            self._sent_msgs_popup_window.destroy()

        if self._is_sent_msgs_popup_open:
            self._sent_msgs_popup_window.lift()
            return

        self._sent_msgs_popup_window = tk.Toplevel()
        self._sent_msgs_popup_window.withdraw()  # built hidden: shown once complete and in place
        self._sent_msgs_popup_window.protocol("WM_DELETE_WINDOW", _on_close)
        self._sent_msgs_popup_window.wm_title("Modify Message")
        self._sent_msgs_popup_window.iconbitmap(PATH_TO_ICON)
        self._sent_msgs_popup_window.resizable(False, False)
        self._is_sent_msgs_popup_open = True

        base_grid = tk.Frame(self._sent_msgs_popup_window, bd=0)
        base_grid.grid(row=0, column=0, sticky="nw", padx=5, pady=5)

        self._sent_msg_displayer = create_message_viewer(base_grid, msgs_list=self._sent_msgs_history,
                                                         displayer_name="Sent Messages", fid_names=self._fid_names, bd=0)
        self._sent_msg_displayer.grid(row=0, column=0, sticky="nw", padx=5, pady=5)

        place_window(self._sent_msgs_popup_window, *SENT_MSGS_WINDOWS_POS)
        self._sent_msgs_popup_window.deiconify()

    def add_to_sent_msg_history(self, msg: Message):
        # Application already appends it to the shared history list
        if self._sent_msg_displayer:
            self._sent_msg_displayer.process_data(msg)

    def close_all_popups(self):
        if self._is_sent_msgs_popup_open:
            self._sent_msgs_popup_window.destroy()
            self._is_sent_msgs_popup_open = False
            self._sent_msg_displayer = None
        self._mcast_msgs.close_all_popups()
        self._tcp_msgs.close_all_popups()

class FunctionPopup:

    def __init__(self, app: "Application", function: Function):
        self.app = app
        self.function = function
        self.is_data_loader = (function.name == "DataLoader")
        self.widgets = app._function_widgets[function.name]

    def _on_close(self):
        self.widgets.msg_emission_panel.close_all_popups()
        self.app._close_function_popup(self.function)  # stop while widgets still exist
        self.widgets.popup_open = False
        self.widgets.popup.destroy()

    def show(self, pos: str = None):
        """ Builds and shows the Function window. pos ("X+Y") places it there instead of at FUNCTION_WINDOWS_POS"""
        if self.widgets.popup_open:
            self.widgets.popup.lift()
            return

        self.widgets.popup = tk.Toplevel()
        self.widgets.popup.withdraw()  # built hidden: shown once complete and in place
        self.widgets.popup.protocol("WM_DELETE_WINDOW", self._on_close)
        self.widgets.popup.wm_title(f"Function: {self.function.name}")
        self.widgets.popup.iconbitmap(PATH_TO_ICON)
        self.widgets.popup.resizable(False, False)
        self.widgets.popup_open = True

        base_grid = tk.LabelFrame(self.widgets.popup, bd=0)
        base_grid.grid(row=0, column=0, sticky="nsew")

        self._build_top(base_grid)
        self._build_buttons(base_grid)
        self._build_config(base_grid)
        self._build_messages(base_grid)
        if pos:
            self.widgets.popup.geometry(f"+{pos}")
        else:
            self.app.place_function_window(self.function.name, self.widgets.popup)
        self.widgets.popup.deiconify()

    def _send(self, msg_bodies: list[MessageBody], target_fid: int):
        self.app._send_command(self.function.name, "send", {"msg_bodies": msg_bodies, "target_fid": target_fid})

    def _build_top(self, base_grid: tk.LabelFrame):
        function = self.function
        widgets = self.widgets

        top_grid = tk.LabelFrame(base_grid, bd=0)
        top_grid.grid(row=0, column=0, sticky="nsew")

        info_grid = tk.LabelFrame(top_grid, bd=0)
        info_grid.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)

        tk.Label(info_grid, text=f"{function.name}", font="Verdana 12 bold").grid(
            row=0, column=0, sticky="nsew", padx=5
        )

        function_id_text = function.fid if function.fid else ""
        fid_widget = tk.Text(info_grid, height=1, borderwidth=0, highlightthickness=0, bg=info_grid.cget("bg"), font="Verdana 8", width=15)
        fid_widget.tag_configure("bold", font=("Verdana", "8", "bold"))
        fid_widget.insert(tk.END, "Function ID: ", "bold")
        fid_widget.insert(tk.END, f"{function_id_text}")
        fid_widget['state'] = 'disable'
        fid_widget.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)
        widgets.function_id_text_gui = fid_widget

        ip_port = tk.Text(info_grid, height=1, borderwidth=0, highlightthickness=0, bg=info_grid.cget("bg"), font="Verdana 8", width=23)
        ip_port.tag_configure("bold", font=("Verdana", "8", "bold"))
        ip_port.insert(tk.END, "IP:Port: ", "bold")
        ip_port.insert(tk.END, f"{function.ip}:{function.port}")
        ip_port['state'] = 'disable'
        ip_port.grid(row=0, column=2, sticky="nsew", padx=5, pady=5)

        status_widget = tk.Text(info_grid, height=1, borderwidth=0, highlightthickness=0, bg=info_grid.cget("bg"), font="Verdana 8", width=25)
        status_widget.tag_configure("bold", font=("Verdana", "8", "bold"))
        status_widget.insert(tk.END, "Status: ", "bold")
        r_status_map = {v: k for k, v in STATUS_MAP.items()}
        status_widget.insert(tk.END, f"{r_status_map[function.status]}")
        status_widget['state'] = 'disable'
        status_widget.grid(row=0, column=3, sticky="nsew", padx=5, pady=5)
        widgets.status_text = status_widget

        condition = tk.Label(top_grid, text=" Not launched ", font="Verdana 8", height=2, bd=1, bg=COLOR_NOT_RUNNING_BG, fg=COLOR_NOT_RUNNING_FG)
        condition.grid(row=0, column=1, sticky="nse", padx=(0, 10), pady=5)
        widgets.condition = condition

        top_grid.columnconfigure(0, weight=0)
        top_grid.columnconfigure(1, weight=1)

    def _build_buttons(self, base_grid: tk.LabelFrame):
        app = self.app
        function = self.function
        widgets = self.widgets

        buttons_grid = tk.LabelFrame(base_grid, text="Controls", font="Verdana 8 bold", bd=2, height=60)
        buttons_grid.grid(row=1, column=0, sticky="nsew", padx=10, pady=5)
        buttons_grid.grid_propagate(False)

        is_function_running = app._processes[function.name].is_running()

        start_stop_text = "Stop" if is_function_running else "Start"
        start_stop_cmd = (
            (lambda: app._stop_function(function=function)) if is_function_running
            else (lambda: app._start_function(function=function))
        )
        app._start_stop_buttons[function.name] = ttk.Button(buttons_grid, text=start_stop_text, width=15, command=start_stop_cmd)
        app._start_stop_buttons[function.name].grid(row=0, column=0, sticky="nsew", padx=(10, 5), pady=5)

        widgets.popup.bind(
            "<Return>",
            lambda e: app._start_function(function=function)
        )

        block_unblock_text = "Unblock tx" if function.tx_blocked else "Block tx"
        block_unblock_cmd = (
            (lambda: app._set_block(function, False, "tx")) if function.tx_blocked
            else (lambda: app._set_block(function, True, "tx"))
        )
        app._block_tx_buttons[function.name] = ttk.Button(buttons_grid, text=block_unblock_text, width=15, command=block_unblock_cmd)
        app._block_tx_buttons[function.name].grid(row=0, column=1, sticky="nsew", padx=5, pady=5)

        block_unblock_text = "Unblock rx" if function.rx_blocked else "Block rx"
        block_unblock_cmd = (
            (lambda: app._set_block(function, False, "rx")) if function.rx_blocked
            else (lambda: app._set_block(function, True, "rx"))
        )
        app._block_rx_buttons[function.name] = ttk.Button(buttons_grid, text=block_unblock_text, width=15, command=block_unblock_cmd)
        app._block_rx_buttons[function.name].grid(row=0, column=2, sticky="nsew", padx=5, pady=5)

        restart = ttk.Button(
            buttons_grid, text="Restart", width=15,
            command=lambda: app._restart_function(name=function.name)
        )
        restart.grid(row=0, column=3, sticky="nsew", padx=5, pady=5)


    def _apply_fid(self):
        raw_value = self._fid_entry_var.get().strip()
        try:
            new_fid = int(raw_value)
        except ValueError:
            print(f"[ERROR] FID invalid: '{raw_value}' is not a number")
            return
        if not (0 <= new_fid <= 255):
            print(f"[ERROR] FID out of range: must be between 0 and 255")
            return
        self.app._change_fid(self.function, new_fid)

    def _build_config(self, base_grid: tk.LabelFrame):
        app = self.app
        function = self.function

        config_grid = tk.LabelFrame(base_grid, text="Configuration", font="Verdana 8 bold", bd=2, height=60)
        config_grid.grid(row=2, column=0, sticky="nsew", padx=10, pady=5)
        config_grid.grid_propagate(False)

        tk.Label(config_grid, text="New FID:").grid(row=0, column=0, sticky="nsew", padx=(10, 0), pady=5)
        self._fid_entry_var = tk.StringVar(value="" if function.fid is None else str(function.fid))  # FID 0 is valid
        fid_entry = ttk.Entry(config_grid, textvariable=self._fid_entry_var, width=7)
        fid_entry.grid(row=0, column=1, sticky="w", pady=5)
        set_fid_button = ttk.Button(config_grid, text="Overwrite FID", width=15, command=self._apply_fid)
        set_fid_button.grid(row=0, column=2, sticky="w", padx=(12, 5), pady=5)

        tk.Label(config_grid, text="Change Status:").grid(row=0, column=3, sticky="nsew", padx=(5, 0), pady=5)
        status_choices = [
            'Fully Op.', 'Fully Op. (Mnt)', 'Degraded Fault',
            'Degraded Op. Mode', 'Non Op. Mode', 'Fail'
        ]
        change_status = ttk.Combobox(config_grid, values=status_choices, state="readonly", width=16)
        change_status.current(function.status.value - 1)
        change_status.bind(
            "<<ComboboxSelected>>",
            lambda e: app._change_status(function, change_status.get())
        )
        change_status.grid(row=0, column=4, sticky="w", pady=5)

        if self.is_data_loader:
            tk.Label(config_grid, text="SCD File:").grid(row=0, column=5, sticky="nsew", padx=(10, 0), pady=5)
            app._scd_path = PathChooser(
                config_grid, lambda e: app._load_scd(function=function, new_path=e),
                must_be_file=True, initial_dir=app._unloaded_dir_path, return_path_obj=True
            )
            app._scd_path.grid(row=0, column=6, sticky="nsew", padx=(0, 5), pady=5)

    def _build_messages(self, base_grid: tk.LabelFrame):
        app = self.app
        function = self.function
        widgets = self.widgets

        box_grid = tk.LabelFrame(base_grid, bd=0)
        box_grid.grid(row=3, column=0, sticky="nsew")

        # Callbacks are used to allow interaction with the GUI to trigger specific actions on the backend (i.e. Function)
        callbacks = MsgConfigCallbacks(
            add=lambda e: app._send_command(function.name, "add_msg", {"msg_body": e}),
            remove=lambda e, f: app._send_command(function.name, "remove_msg", {"msg_name": e, "is_tcp": f}),
            send=lambda e, f=None: self._send(e, f),
            update=lambda e: app._send_command(function.name, "update_msg", {"msg_body_its": e}),
            fid_names=app.fid_names,
            known_fids=lambda: [fid for fid in app.known_fids() if fid != str(function.fid)],  # not to itself
        )

        msg_emission_panel = MessageEmissionPanel(
            box_grid, function.function_msgs(), app._function_histories[function.name].tx, callbacks
        )
        msg_emission_panel.grid(row=0, column=0, sticky="nw", padx=5, pady=5)
        widgets.msg_emission_panel = msg_emission_panel

        rx_msg_displayer = create_message_viewer(
            box_grid, msgs_list=app._function_histories[function.name].rx, displayer_name="Rx Messages",
            fid_names=app.fid_names
        )
        rx_msg_displayer.grid(row=0, column=1, sticky="nw", padx=5, pady=5)
        widgets.rx_msg_displayer = rx_msg_displayer


class ScenarioPopup(tk.Toplevel):
    """ "Open scenario": opens one scenario, or loads a folder of scenarios and steps through them (Previous / Next)"""

    _EXTENSIONS = (".json", ".yaml", ".yml")

    def __init__(self, master):
        super().__init__(master)
        self._app = master
        self.title("Scenarios")
        self.iconbitmap(PATH_TO_ICON)
        self.resizable(False, False)
        self._files: list[Path] = []
        self._index = -1
        self._playing = False    # auto play running
        self._paused = False     # auto play paused: Continue keeps the time left
        self._remaining = 0      # seconds until the next scenario of the auto play
        self._tick_id = None
        self.protocol("WM_DELETE_WINDOW", self._on_close)

        single = tk.LabelFrame(self, text="Single scenario", font="Verdana 8 bold", bd=2)
        single.grid(row=0, column=0, sticky="nsew", padx=5, pady=0)
        single.columnconfigure(1, weight=1)

        ttk.Button(single, text="New scenario", width=15,
                   command=lambda: self._app.open_scenario(parent=self)).grid(row=0, column=0, padx=5, pady=5)

        self._current_label = tk.Label(single, text="", anchor="w", width=30)
        self._current_label.grid(row=0, column=1, columnspan=2, sticky="ew", padx=0, pady=5)

        series = tk.LabelFrame(self, text="Scenario list", font="Verdana 8 bold", bd=2)
        series.grid(row=1, column=0, sticky="nsew", padx=5, pady=0)
        series.columnconfigure(1, weight=1)

        ttk.Button(series, text="Load folder", width=15, command=self._load_folder).grid(row=0, column=0, padx=5, pady=5)

        self._folder_label = tk.Label(series, text="No folder loaded", anchor="w", width=30)
        self._folder_label.grid(row=0, column=1, columnspan=2, sticky="ew", padx=0, pady=5)

        self._prev_button = ttk.Button(series, text="< Previous", width=15, command=lambda: self._step(-1), state="disabled")
        self._prev_button.grid(row=1, column=0, padx=5, pady=5)

        self._position_label = tk.Label(series, text="", width=15)
        self._position_label.grid(row=1, column=1, padx=5, pady=5)

        self._next_button = ttk.Button(series, text="Next >", width=15, command=lambda: self._step(1), state="disabled")
        self._next_button.grid(row=1, column=2, padx=5, pady=5)

        self._build_auto_play()

        self.bind("<Left>", lambda e: self._step(-1))
        self.bind("<Right>", lambda e: self._step(1))
        self.columnconfigure(0, weight=1)  # the three frames stretch to the window width
        self.update_idletasks()
        width = max(master.winfo_width(), self.winfo_reqwidth())  # as wide as the main window (never cut)
        self.geometry(f"{width}x{self.winfo_reqheight()}")
        place_window(self, *SCENARIO_WINDOW_POS)

    def _build_auto_play(self):
        frame = tk.LabelFrame(self, text="Auto play", font="Verdana 8 bold", bd=2)
        frame.grid(row=2, column=0, sticky="nsew", padx=5, pady=(0, 5))
        frame.columnconfigure(1, weight=1)  # the spare width goes to the middle: Play/Continue ends on the right, like Next

        time = tk.LabelFrame(frame, text="", font="Verdana 8 bold", bd=0)
        time.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)

        tk.Label(time, text="Time:").grid(row=0, column=0, sticky="nsew", padx=0, pady=0)
        self._seconds_var = tk.StringVar(value="5")
        self._seconds_box = ttk.Spinbox(time, from_=1, to=3600, width=8, textvariable=self._seconds_var)
        self._seconds_box.grid(row=0, column=1, sticky="nsew", padx=0, pady=0)

        self._countdown_label = tk.Label(frame, text="", anchor="center", width=15)
        self._countdown_label.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)

        self._play_button = ttk.Button(frame, text="Play", width=15, command=self._toggle_play, state="disabled")
        self._play_button.grid(row=0, column=2, sticky="nsew", padx=5, pady=5)

    def _seconds(self) -> int | None:
        """ Seconds of the spinbox, None (and red) if it is not an integer >= 1"""
        try:
            seconds = int(self._seconds_var.get())
        except ValueError:
            seconds = 0
        self._seconds_box.config(style="TSpinbox" if seconds >= 1 else "Error.TSpinbox")
        return seconds if seconds >= 1 else None

    def _toggle_play(self):
        """ Play -> Pause -> Continue -> Pause ... The time left is kept while paused"""
        if self._playing:
            self._pause()
            return
        if not self._paused:  # starting (not continuing): full interval
            seconds = self._seconds()
            if seconds is None:
                print("[ERROR] Scenario list: seconds between scenarios must be an integer >= 1")
                return
            self._remaining = seconds
        self._playing = True
        self._paused = False
        self._play_button.config(text="Pause")
        self._tick()

    def _pause(self):
        self._playing = False
        self._paused = True
        self._cancel_tick()
        self._remaining += 1  # the second being counted when paused is counted again on Continue
        self._play_button.config(text="Continue")
        self._countdown_label.config(text=f"Paused, next in {self._remaining}s")

    def _stop_play(self, text: str = ""):
        self._playing = False
        self._paused = False
        self._remaining = 0
        self._cancel_tick()
        self._play_button.config(text="Play")
        self._countdown_label.config(text=text)

    def _tick(self):
        """ Once per second while playing: counts down and applies the next scenario at 0"""
        self._tick_id = None
        if not self._playing:
            return
        if self._index >= len(self._files) - 1:
            self._stop_play("End of the list")
            return
        if self._remaining <= 0:
            self._step(1)
            if self._index >= len(self._files) - 1:
                self._stop_play("End of the list")
                return
            seconds = self._seconds()
            if seconds is None:  # changed to a wrong value while playing
                self._pause()
                return
            self._remaining = seconds
        self._countdown_label.config(text=f"Next in {self._remaining} s")
        self._remaining -= 1
        self._tick_id = self.after(1000, self._tick)

    def _cancel_tick(self):
        if self._tick_id is not None:
            self.after_cancel(self._tick_id)
            self._tick_id = None

    def _on_close(self):
        self._cancel_tick()
        self.destroy()

    def _load_folder(self):
        folder = filedialog.askdirectory(parent=self, title="Folder of scenarios", initialdir=SCENARIO_DIR)
        if not folder:
            return
        files = sorted(p for p in Path(folder).iterdir() if p.suffix.lower() in self._EXTENSIONS)
        if not files:
            print(f"[ERROR] Scenario list: There are no scenarios.")
            return
        self._stop_play()
        self._files = files
        self._index = -1
        self._play_button.config(state="normal")
        self._folder_label.config(text=f"{Path(folder).name} ({len(files)} scenarios)")
        print(f"[INFO] Scenario list: {len(files)} scenarios loaded.")
        self._step(1)  # applies the first one

    def _step(self, delta: int):
        """ Applies the previous (-1) or next (+1) scenario of the list"""
        new_index = self._index + delta
        if not self._files or not 0 <= new_index < len(self._files):
            return
        self._index = new_index
        path = self._files[new_index]
        print(f"[INFO] Scenario list: {new_index + 1}/{len(self._files)} {path.name}")
        ok = self._app.run_scenario_file(path, confirm=False)
        self._position_label.config(text=f"{new_index + 1} / {len(self._files)}")
        self._current_label.config(text=path.name if ok else f"{path.name}: error, see the console",
                                   bg=THEME.bg if ok else THEME.error)
        self._prev_button.config(state="normal" if new_index > 0 else "disabled")
        self._next_button.config(state="normal" if new_index < len(self._files) - 1 else "disabled")

