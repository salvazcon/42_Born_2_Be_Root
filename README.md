# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link

    def _open_scenario_popup(self):
        popup = self._scenario_popup
        if popup is not None and popup.winfo_exists():
            popup.lift()
            return
        self._scenario_popup = ScenarioPopup(self)

    def open_scenario(self, parent: tk.Misc = None):
        """ Asks for one scenario file and applies it ("Open new scenario")"""
        path = filedialog.askopenfilename(
            parent=parent, title="Open scenario", initialdir=SCENARIOS_DIR,
            filetypes=[("Scenario", "*.json *.yaml *.yml"), ("All files", "*.*")],
        )
        if path:
            self.run_scenario_file(Path(path))

    def run_scenario_file(self, path: Path, confirm: bool = True) -> bool:
        """ Loads a scenario template and configures the Functions as if the user pressed the buttons.
        confirm=False: no question before restarting open Functions (stepping through a scenario list)"""
        try:
            scenario = load_scenario(path, known_functions=list(self._functions))
        except ScenarioError as e:
            print(f"[ERROR] Scenario: {e}")
            if confirm:
                messagebox.showerror("Scenario error", str(e))
            return False
        affected_open = [f.name for f in scenario.functions if self._function_widgets[f.name]["popup_open"]]
        if confirm and affected_open and not messagebox.askyesno(
            "Open scenario", f"{', '.join(affected_open)} will be restarted with the scenario values. Continue?"
        ):
            return False
        apply_scenario(self, scenario)
        return True
