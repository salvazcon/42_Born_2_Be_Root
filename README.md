# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link


    def _build_auto_play(self):
        frame = tk.LabelFrame(self, text="Auto play", font="Verdana 8 bold", bd=2)
        frame.grid(row=2, column=0, sticky="ew", padx=10, pady=(0, 10))

        tk.Label(frame, text="Seconds between scenarios:").grid(row=0, column=0, sticky="w", padx=5, pady=5)
        self._seconds_var = tk.StringVar(value="5")
        self._seconds_box = tk.Spinbox(frame, from_=1, to=3600, width=6, textvariable=self._seconds_var,
                                       bg=THEME.field)
        self._seconds_box.grid(row=0, column=1, sticky="w", padx=5)

        self._play_button = ttk.Button(frame, text="Play", width=15, command=self._toggle_play, state="disabled")
        self._play_button.grid(row=1, column=0, sticky="w", padx=5, pady=5)
        self._countdown_label = tk.Label(frame, text="", anchor="w", width=25)
        self._countdown_label.grid(row=1, column=1, sticky="w", padx=5)

    def _seconds(self) -> int | None:
        """ Seconds of the spinbox, None (and red) if it is not an integer >= 1"""
        try:
            seconds = int(self._seconds_var.get())
        except ValueError:
            seconds = 0
        self._seconds_box.config(bg=THEME.field if seconds >= 1 else THEME.error)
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
        self._countdown_label.config(text=f"Paused, next in {self._remaining} s")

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
