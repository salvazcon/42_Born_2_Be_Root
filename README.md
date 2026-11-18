# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link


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

        single = tk.LabelFrame(self, text="Single scenario", font="Verdana 8 bold", bd=2)
        single.grid(row=0, column=0, sticky="ew", padx=10, pady=10)
        ttk.Button(single, text="Open new scenario", width=25,
                   command=lambda: self._app.open_scenario(parent=self)).grid(row=0, column=0, padx=5, pady=5)

        series = tk.LabelFrame(self, text="Scenario list", font="Verdana 8 bold", bd=2)
        series.grid(row=1, column=0, sticky="ew", padx=10, pady=(0, 10))
        ttk.Button(series, text="Load folder", width=15, command=self._load_folder).grid(
            row=0, column=0, padx=5, pady=5)
        self._folder_label = tk.Label(series, text="No folder loaded", anchor="w", width=40)
        self._folder_label.grid(row=0, column=1, columnspan=2, sticky="ew", padx=5)

        self._prev_button = ttk.Button(series, text="< Previous", width=15, command=lambda: self._step(-1),
                                       state="disabled")
        self._prev_button.grid(row=1, column=0, padx=5, pady=5)
        self._position_label = tk.Label(series, text="", width=12)
        self._position_label.grid(row=1, column=1, padx=5)
        self._next_button = ttk.Button(series, text="Next >", width=15, command=lambda: self._step(1),
                                       state="disabled")
        self._next_button.grid(row=1, column=2, padx=5, pady=5)

        self._current_label = tk.Label(series, text="", anchor="w", justify="left", wraplength=380)
        self._current_label.grid(row=2, column=0, columnspan=3, sticky="ew", padx=5, pady=(0, 5))

        self.bind("<Left>", lambda e: self._step(-1))
        self.bind("<Right>", lambda e: self._step(1))
        place_window(self, *SCENARIO_WINDOW_POS)

    def _load_folder(self):
        folder = filedialog.askdirectory(parent=self, title="Folder of scenarios", initialdir=SCENARIOS_DIR)
        if not folder:
            return
        files = sorted(p for p in Path(folder).iterdir() if p.suffix.lower() in self._EXTENSIONS)
        if not files:
            print(f"[ERROR] Scenario list: there are no scenarios in {folder}")
            return
        self._files = files
        self._index = -1
        self._folder_label.config(text=f"{Path(folder).name} ({len(files)} scenarios)")
        print(f"[INFO] Scenario list: {len(files)} scenarios loaded from {folder}")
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
