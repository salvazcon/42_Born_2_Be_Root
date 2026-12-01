    def _build_msg_popup(self, master: tk.Toplevel, msg_name: str, msg_body: MessageBody,
                         is_mcast: bool) -> DraggableItemManager:
        """ Contents of a Message config window. Multicast and TCP windows are the same,
        except that a TCP message also has the destination Function FID"""
        base_grid = tk.Frame(master, bd=0)
        base_grid.grid(row=0, column=0, sticky="nsew")

        # Title: message name (and its rate, only multicast messages are periodic)
        top_grid = tk.Frame(base_grid, bd=0)
        top_grid.grid(row=0, column=0, sticky="nw", padx=5, pady=5)
        tk.Label(top_grid, text=msg_name, font="Verdana 9 bold").grid(row=0, column=0, sticky="nw", padx=5, pady=5)
        if is_mcast:
            tk.Label(top_grid, text=f"{msg_body.RATE_HZ}Hz", font="Verdana 9").grid(
                row=0, column=1, sticky="ne", padx=5, pady=5)

        # Iteration counter and (+) button
        button_grid = tk.Frame(base_grid, bd=0)
        button_grid.grid(row=2, column=0, columnspan=3, sticky="nsew", padx=5, pady=5)
        label_it = tk.Label(button_grid, text=f"1/{msg_body.MAX_IT}")
        label_it.grid(row=0, column=0, columnspan=3, sticky="nsew", padx=0, pady=5)
        add_button = ttk.Button(button_grid, text="(+)")
        add_button.grid(row=1, column=0, columnspan=3, sticky="nsew", padx=5, pady=5)
        row = 2

        # TCP only: destination Function
        dest_fid_combobox = None
        if not is_mcast:
            tk.Label(button_grid, text="Function FID: ", width="20", height=1).grid(
                row=row, column=0, sticky="nsew", padx=5, pady=5)

            def refresh_dest_fids():  # every time the list is opened: FIDs change while the program runs
                values = self._callbacks["known_fids"]()  # every known FID except this Function's own
                dest_fid_combobox.configure(values=values)
                if dest_fid_combobox.get() not in values:
                    dest_fid_combobox.set(values[0] if values else "")

            dest_fid_combobox = ttk.Combobox(button_grid, width="20", state="readonly", postcommand=refresh_dest_fids)
            refresh_dest_fids()
            dest_fid_combobox.grid(row=row, column=1, padx=5, pady=5)
            row += 1

        # Iterations of the message
        manager = DraggableItemManager(
            base_grid,
            bg=THEME.bg,
            width=400 if is_mcast else 440,
            height=460 if is_mcast else 430,
            msg_body=msg_body,
            validate_msg_callback=self._modify_msg,
            send_callback=self._callbacks["send"],
            update_callback=lambda it_n, max_it, iters, body, lbl=label_it, btn=add_button:
                self._update_msg_body_it(it_n, max_it, iters, body, lbl, btn),
            dest_fid_widget=dest_fid_combobox,
            history=self._msg_config_history.get(msg_name),
        )
        add_button.config(command=manager._create_draggable_msg)
        manager.grid(row=1, column=0, sticky="nw", padx=5, pady=5)

        # Clear / Manual send / Update values
        for column, (text, command) in enumerate((("Clear message", manager.clear),
                                                  ("Manual send", manager.send),
                                                  ("Update values [↵]", manager.validate_all_entries))):
            ttk.Button(button_grid, text=text, width="20", command=command).grid(
                row=row, column=column, sticky="nsew", padx=5, pady=5)
        master.bind("<Return>", lambda e: manager.validate_all_entries())
        row += 1

        # Value String + Fill in
        csv_base = tk.Frame(button_grid, bd=0)
        csv_base.grid(row=row, column=0, columnspan=3, sticky="nsew")
        tk.Label(csv_base, text="Value String:").grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        csv_var = tk.StringVar()
        csv_entry = tk.Entry(csv_base, textvariable=csv_var, width=30 if is_mcast else 35, bg=THEME.field)
        csv_entry.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)

        def fill_in():  # red until a Fill in works (wrong text, number of values or a value out of range)
            ok = manager.fill_from_csv(csv_var.get())
            csv_entry.config(bg=THEME.field if ok else THEME.error)

        ttk.Button(csv_base, text="Fill in", width="20", command=fill_in).grid(
            row=0, column=2, sticky="nsew", padx=5, pady=5)
        return manager
