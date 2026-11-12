# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link

"""
FileEditor.py

Data file editor: opens, edits and saves the JSON data files (SCD/MDD) without leaving the simulator.
DataFileEditorWindow is the window that Application opens with "Open data files editor"; it holds a FileEditor
(text, Save/Undo/Redo) with a SearchBar under it.
"""
import json
import tkinter as tk
from tkinter import ttk, messagebox, filedialog, font
from pathlib import Path

from Constants import *
from Theme import THEME
from Widgets import place_window


class DataFileEditorWindow(tk.Toplevel):
    """ Window of the data file editor. Closing it asks first if there are unsaved changes"""

    def __init__(self, master: tk.Misc, dir_path: str = None):
        super().__init__(master)
        self.protocol("WM_DELETE_WINDOW", self._on_close)
        self.wm_title("Data File Editor")
        self.iconbitmap(PATH_TO_ICON)
        self.resizable(False, False)

        self.editor = FileEditor(self, dir_path, 20, 60)
        self.editor.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        self.columnconfigure(0, weight=1)
        self.rowconfigure(0, weight=1)
        place_window(self, *EDIT_WINDOWS_POS)

    def update_dir_path(self, new_path: str):
        self.editor.update_dir_path(new_path)

    def confirm_discard(self) -> bool:
        return self.editor.confirm_discard()

    def _on_close(self):
        if not self.confirm_discard():
            return  # Cancel: the editor stays open
        self.destroy()


class SearchBar(tk.Frame):
    """ Searches within a tkinter.Text and highlights the searched text

    Attributes:
        _text (tk.Text): text box in which to find the searched text
        _count (tk.StringVar): keeps the length of the searched text
        _search_string (tk.StringVar): searched text
    """

    def __init__(self, master: tk.LabelFrame, text: tk.Text, width: int = 50):
        super().__init__(master)

        self._text: tk.Text = text
        self._count: tk.StringVar = tk.StringVar()

        search_grid = tk.LabelFrame(self, bd=0)
        label = tk.Label(search_grid, bd=0, text="Search:")
        self._search_string: tk.StringVar = tk.StringVar()
        self._search_string.trace_add("write", lambda *args: self._search())
        entry = ttk.Entry(search_grid, textvariable=self._search_string, width=width)

        self._matches: list[str] = []  # start position of every match
        self._match_idx = -1
        self._matches_label = tk.Label(search_grid, text="", fg=COLOR_GRAY, width=18, anchor="w")
        entry.bind("<Return>", self._next_match)  # Enter: go to the next match

        label.grid(row=0, column=0, sticky="nsew", pady=5)
        search_grid.grid(row=0, column=0, sticky="nsew")
        entry.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)
        self._matches_label.grid(row=0, column=2, sticky="w")

    def _search(self):
        """ Highlights every match while typing, and shows how many there are"""
        self._text.tag_remove("highlight", "1.0", tk.END)
        self._matches, self._match_idx = [], -1
        query = self._search_string.get()
        if not query or query.isspace():
            self._count.set("0")
            self._matches_label.config(text="")
            return
        start_pos = "1.0"
        while True:
            pos = self._text.search(
                query,
                start_pos,
                stopindex=tk.END,
                regexp=False,
                count=self._count
            )
            if not pos:
                break
            end_pos = f"{pos} + {self._count.get()}c"
            self._text.tag_add("highlight", pos, end_pos)
            self._matches.append(pos)
            start_pos = end_pos
        n = len(self._matches)
        self._matches_label.config(text=f"{n} match{'es' if n != 1 else ''} (Enter: next)" if n else "No matches")
        if self._matches:
            self._next_match()  # show the first one

    def _next_match(self, event=None):
        if not self._matches:
            return
        self._match_idx = (self._match_idx + 1) % len(self._matches)
        pos = self._matches[self._match_idx]
        self._text.tag_remove("sel", "1.0", tk.END)
        self._text.tag_add("sel", pos, f"{pos} + {len(self._search_string.get())}c")
        self._text.see(pos)
        self._matches_label.config(text=f"{self._match_idx + 1} / {len(self._matches)} (Enter: next)")


class FileEditor(tk.Frame):
    """ JSON file editor, with a SearchBar for searching within the text and buttons for saving, undoing and redoing

        Attributes:
            _current_file (str): path to current file
            _path (str): current path, may start from a supplied directory path
            _file_entry (ttk.Entry): ttk.Entry where the file name is displayed
            _text_area (ttk.Text): tk.Text where the file contents are displayed
    """

    def __init__(self, master: tk.LabelFrame, dir_path: str, height: int = 20, width: int = 60):
        super().__init__(master)

        self._current_file: str = None
        self._path: str = dir_path if dir_path else None
        self.master.bind("<Control-s>", self._save_file_wrapper)

        # Select File
        select_file_grid = tk.LabelFrame(self, text="", bd=0)
        select_file_grid.grid(row=0, column=0, columnspan=2, sticky="nsew", pady=5)
        file_txt = tk.Label(select_file_grid, text="File:", bd=0)
        file_txt.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        file_path_text = tk.StringVar()
        self._file_entry = ttk.Entry(select_file_grid, textvariable=file_path_text, width=30)
        self._file_entry.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)
        self._file_entry["state"] = "readonly"
        open_file_button = ttk.Button(select_file_grid, text="Browse...", width=20, command=self._open_file)
        open_file_button.grid(row=0, column=2, sticky="nsew", padx=5, pady=5)

        # Text
        self._text_area = tk.Text(self, undo=True, wrap="none", height=height, width=width)
        self._text_area["state"] = "disabled"
        self._text_area.config(bg=THEME.disabled)
        self._text_area.tag_configure("highlight", background=THEME.highlight)
        self._text_area.grid(row=1, column=0, columnspan=2, sticky="nsew", padx=5, pady=5)
        text_font = font.Font(font=self._text_area["font"])
        tab_width = text_font.measure("    ")
        self._text_area.configure(tabs=(tab_width,))

        # Search Bar
        search_grid = tk.LabelFrame(self, bd=0)
        search_grid.grid(row=2, column=0, columnspan=2, sticky="nsew", pady=5)
        search_bar = SearchBar(search_grid, self._text_area, 60)
        search_bar.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)

        # Bottom Buttons
        button_grid = tk.LabelFrame(self, bd=0)
        button_grid.grid(row=3, column=0, sticky="nsew", padx=5, pady=5)
        save_changes_button = ttk.Button(button_grid, text="Save: Ctrl+S", width=20, command=self._save_file)
        save_changes_button.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        undo_button = ttk.Button(button_grid, text="Undo: Ctrl+Z", width=20, command=self._safe_undo)
        undo_button.grid(row=0, column=1, sticky="nsew", padx=5, pady=5)
        redo_button = ttk.Button(button_grid, text="Redo: Ctrl+Y", width=20, command=self._safe_redo)
        redo_button.grid(row=0, column=2, sticky="nsew", padx=5, pady=5)

        for i in range(4):
            self.columnconfigure(i, weight=1)
            self.rowconfigure(i, weight=1)

    def _open_file(self):
        if not self.confirm_discard():
            return

        file_path = filedialog.askopenfilename(  # starts in "Path to data files", if one was chosen
            parent=self, initialdir=self._path,
            filetypes=[("JSON Files", "*.json"), ("All files", "*.*")]
        )
        if file_path:
            try:
                with open(file_path, "r", encoding="utf-8") as f:
                    raw_text = f.read()

                self._text_area["state"] = "normal"
                self._text_area.config(bg=THEME.field)
                self._text_area.delete("1.0", tk.END)
                self._current_file = file_path
                self._file_entry["state"] = "normal"
                self._file_entry.delete(0, tk.END)
                self._file_entry.insert(0, self._shown_name(file_path))
                self._file_entry["state"] = "readonly"

                try:
                    json_data = json.loads(raw_text)
                    self._text_area.insert("1.0", json.dumps(json_data, indent=4, ensure_ascii=False))
                except json.JSONDecodeError as e:
                    self._text_area.insert("1.0", raw_text)
                    messagebox.showwarning(
                        "Warning",
                        f"Loading a file with JSON formatting errors:\n{e}", parent=self
                    )
                self._text_area.edit_reset()  # Ctrl+Z must not undo the loading of the file
                self._text_area.edit_modified(False)
            except Exception as e:
                messagebox.showerror("Error", f"Could not open file:\n{e}", parent=self)

    def _shown_name(self, file_path: str) -> str:
        """ Path relative to "Path to data files" when the file is inside it, the full path otherwise"""
        if self._path:
            try:
                return str(Path(file_path).relative_to(self._path))
            except ValueError:
                pass
        return str(Path(file_path))

    def _save_file_wrapper(self, event: tk.Event):
        self._save_file()

    def _save_file(self) -> bool:
        """ Saves the file. Returns True if it was saved"""
        if not self._current_file:
            return False

        raw_content = self._text_area.get("1.0", tk.END).strip()
        try:
            json_data = json.loads(raw_content)
            with open(self._current_file, "w", encoding="utf-8") as f:
                json.dump(json_data, f, indent=4, ensure_ascii=False)  # accents and ñ kept as they are
            self._text_area.edit_modified(False)
            messagebox.showinfo("Info", "File saved", parent=self)
            return True
        except json.JSONDecodeError as e:
            messagebox.showerror("Error", f"Could not save file:\n{e}", parent=self)
            return False

    def confirm_discard(self) -> bool:
        """ Before closing the editor or opening another file: True if there are no unsaved changes or the user
        saved/discarded them, False if the user cancelled"""
        if not self._current_file or not self._text_area.edit_modified():
            return True
        answer = messagebox.askyesnocancel(
            "Unsaved changes", f"Save the changes to {self._file_entry.get()}?", parent=self
        )
        if answer is None:  # Cancel
            return False
        return self._save_file() if answer else True

    def update_dir_path(self, new_path: str):
        if new_path != self._path:
            self.confirm_discard()  # the file will be closed: offer to save it first
            self._path = new_path
            self._remove_file()

    def _remove_file(self):
        self._text_area["state"] = "normal"
        self._text_area.delete("1.0", tk.END)
        self._text_area.config(bg=THEME.disabled)
        self._text_area["state"] = "disabled"
        self._current_file = None  # nothing to save until a file is opened again
        self._text_area.edit_reset()
        self._text_area.edit_modified(False)
        self._file_entry["state"] = "normal"
        self._file_entry.delete(0, tk.END)
        self._file_entry["state"] = "readonly"

    def _safe_undo(self):
        try:
            self._text_area.edit_undo()
        except Exception:
            print("[INFO] Nothing to undo")

    def _safe_redo(self):
        try:
            self._text_area.edit_redo()
        except Exception:
            print("[INFO] Nothing to redo")
