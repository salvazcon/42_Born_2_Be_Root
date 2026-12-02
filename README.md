"""
This module provides custom widgets derived from existing tkInter ones, extending functionalities needed
by the Application.
"""

import tkinter as tk
import time
import re
from dataclasses import dataclass
from tkinter import ttk, filedialog
from pathlib import Path

from Messages import *
from Constants import *
from Theme import THEME


def place_window(window: tk.Misc, x: int, y: int):
    """ Moves a window so its top-left corner is at (x, y), keeping it fully inside the screen"""
    window.update_idletasks()
    max_x = window.winfo_screenwidth() - window.winfo_reqwidth()  # req size: also valid while it is hidden
    max_y = window.winfo_screenheight() - window.winfo_reqheight()
    window.geometry(f"+{max(0, min(x, max_x))}+{max(0, min(y, max_y))}")


def field_limits(field_type) -> dict | None:
    """ {"min", "max"} of a ctypes field type (an array field: of its elements), None if it has no limits"""
    return CTYPES_LIMITS.get(field_type._type_ if hasattr(field_type, "_length_") else field_type)


class PathChooser(tk.Frame):
    """ Provides a way to load a path, creating a Path object

    Attributes:
        _on_load (callable): method to call when path is loaded
        _path_var (tk.StringVar): string representation of the Path (e.g.: "C:\\Users\\...")
        _must_be_file (boolean): forces PathChooser to only show files to user
        _initial_dir (str): initial directory to start search from
        _return_path_obj (boolean): indicates whether to return a Path object or a string representing the path
        _dialog_open (boolean): Indicador para saber si hay una ventana de ruta abierta
    """

    def __init__(self, master: tk.LabelFrame, on_load: callable,
                 must_be_file: bool = False, initial_dir: str = None,
                 return_path_obj: bool = False):
        super().__init__(master)

        self._on_load: callable = on_load
        self._path_var: tk.StringVar = tk.StringVar()
        self._must_be_file: bool = must_be_file
        self._initial_dir: str = initial_dir
        self._return_path_obj: bool = return_path_obj
        self._dialog_open: bool = False

        entry = ttk.Entry(self, textvariable=self._path_var, width=25)
        entry.grid(row=1, column=0, padx=5, pady=5)
        entry.bind("<Return>", self._apply_typed_path)  # a path can also be typed (or pasted) and applied with Enter
        self._button = ttk.Button(self, text="Browse...", width=25, command=self._choose_path)
        self._button.grid(row=1, column=1, padx=5, pady=5)

    def _choose_path(self) -> Path | str:
        if self._dialog_open:
            return
        self._dialog_open = True
        self._button.config(state="disabled")
        try:
            if self._must_be_file:
                path = filedialog.askopenfilename(
                    title="Select File",
                    initialdir=self._initial_dir,
                    filetypes=[("JSON Files", "*.json")]
                )
            else:
                path = filedialog.askdirectory(title="Select Folder")

            if path:
                self._load(Path(path))
        finally:
            self._dialog_open = False
            try:
                self._button.config(state="normal")
            except tk.TclError:
                pass

    def _apply_typed_path(self, event=None):
        typed = self._path_var.get().strip().strip('"')
        path = Path(typed)
        if not (path.is_file() if self._must_be_file else path.is_dir()):
            print(f"[ERROR] {'File' if self._must_be_file else 'Folder'} not found: {typed}")
            return
        self._load(path)

    def _load(self, path: Path):
        self._path_var.set(str(path))
        self._on_load(path if self._return_path_obj else str(path))

    def set_path(self, path: Path):
        self._path_var.set(str(path))


class ScrollableFrame(tk.Frame):
    """ Builds a tk.Frame whose contents can be scrolled

    Attributes:
        canvas (tk.Canvas): base widget to build upon
        scrollable_content (tk.Frame): tk.Frame to place the content
        _canvas_window (int): item id of the embedded widget on the canvas

    """

    def __init__(self, master: tk.LabelFrame, width: int, height: int, bg: str, *args, **kwargs):
        super().__init__(master, width=width, height=height, bg=bg, *args, **kwargs)

        self.canvas: tk.Canvas = tk.Canvas(self, width=width, height=height, highlightthickness=0)
        self.scrollable_content: tk.Frame = tk.Frame(self.canvas, bg=bg)
        self._canvas_window: int = self.canvas.create_window(
            (0, 0), window=self.scrollable_content, anchor="nw"
        )
        scrollbar = ttk.Scrollbar(self, orient="vertical", command=self.canvas.yview)

        self.canvas.bind("<Configure>", self._on_canvas_configure)
        self.canvas.configure(yscrollcommand=scrollbar.set)
        self.canvas.grid(row=0, column=0, sticky="nsew")
        scrollbar.grid(row=0, column=1, sticky="ns")
        self.grid_propagate(False)
        self.grid_rowconfigure(0, weight=1)
        self.grid_columnconfigure(0, weight=1)
        self.scrollable_content.bind(
            "<Configure>",
            lambda e: self.canvas.configure(scrollregion=self.canvas.bbox("all"))
        )
        self.bind("<Enter>", self._bind_mousewheel)

    def _bind_mousewheel(self, event: tk.Event):
        self.canvas.bind_all("<MouseWheel>", self._on_mousewheel)
        self.canvas.bind_all("<Button-4>", self._on_mousewheel) # Linux scroll up
        self.canvas.bind_all("<Button-5>", self._on_mousewheel) # Linux scroll down

    def _on_canvas_configure(self, event: tk.Event):
        self.canvas.itemconfig(self._canvas_window, width=event.width)

    def _on_mousewheel(self, event: tk.Event):
        if not self.canvas.winfo_exists():
            return
        if event.num == 4:
            self.canvas.yview_scroll(-1, "units")
        elif event.num == 5:
            self.canvas.yview_scroll(1, "units")
        else:
            self.canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")

    def get_content_frame(self) -> tk.Frame:
        return self.scrollable_content


class MultiSelectDropdown(tk.Frame):
    """ Creates a dropdown menu allowing multiple selections.

    Attributes:
        _state (str):
        _menu_button (tk.Menubutton): button to prompt open the menu
        _arrow_button (tk.Label): tk.Label placed on top of the _menu_button, showing an inverted triangle
        _menu (tk.Menu): menu where options are to appear
        _in_menu (bool): indicates whether menu is open or not
        _choices_vars (dict[str, tk.InVar]): dictionary mapping choices to their state (selected/deselected)
        _must_have_one (bool): if True, forces the MultiSelectDropdown to always have at least one option selected
        _first_must_be (bool): if True, forces the first option to be selected
        _on_select (callable): method to call when an option is selected/deselected
        options (list[str]): list of options to be displayed on the menu
    """

    def __init__(self, master: tk.LabelFrame, options: list[str], must_have_one: bool = True,
                 first_must_be: bool = False, start_checked: bool = False,
                 on_select: callable = None, starting_options: list[str] | None = None, **kwargs):
        super().__init__(master)

        self._state: str = kwargs.pop("state", tk.NORMAL)
        self._menu_button: tk.Menubutton = tk.Menubutton(
            self, indicatoron=False, borderwidth=0, relief="groove",
            bg=THEME.panel, activebackground=THEME.hover, text="v",
            anchor="center", width=1, height=1
        )
        self._menu: tk.Menu = tk.Menu(self._menu_button, tearoff=False)
        self._in_menu: bool = False
        self._choices_vars: dict[str, tk.IntVar] = {}
        self._must_have_one: bool = must_have_one
        self._first_must_be: bool = first_must_be
        self._on_select: callable = on_select
        self.options: list[str] = list(options)  # own copy: add_option must not change the caller's list

        self._menu_button.grid(row=0, column=0, sticky="nsew")

        self._menu_button.bind("<Enter>", lambda e=None: self._on_hover(THEME.hover, 1))
        self._menu_button.bind("<Leave>", lambda e=None: self._on_hover(THEME.panel, 0))
        self._menu_button.bind("<Button-1>", self._show_menu)

        self._menu.add_command(label="Select all", command=self.select_all)
        self._menu.add_command(label="Uncheck all", command=self.select_none)
        self._menu.add_separator()

        for i, option in enumerate(options):
            if start_checked or (starting_options and option in starting_options):
                initial_value = 1
            else:
                cond = (self._must_have_one or self._first_must_be) and not starting_options
                initial_value = 1 if i == 0 and cond else 0
            var = tk.IntVar(value=initial_value)
            cmd = lambda name=option, var=var: self._update_button_text(var)
            col_break = 1 if (i > 0 and i % 15 == 0) else 0
            self._menu.add_checkbutton(
                label=option, variable=var, onvalue=1, offvalue=0,
                command=cmd, columnbreak=col_break
            )
            self._choices_vars[option] = var

        self.config(state=self._state)

    def select_all(self):
        for var in self._choices_vars.values():
            var.set(1)
        self._update_button_text()

    def select_none(self):
        for option, var in self._choices_vars.items():
            var.set(1 if (self._must_have_one and option == self.options[0]) else 0)
        self._update_button_text()

    def _on_hover(self, color: str, borderwidth: int):
        if self._state != tk.DISABLED and not self._in_menu:
            self._menu_button.config(bg=color, borderwidth=borderwidth)

    def _show_menu(self, event: tk.Event):
        self._in_menu = True
        b = self._menu_button
        x = b.winfo_rootx()
        y = b.winfo_rooty() - self._menu.winfo_reqheight()
        self._menu.tk_popup(x, y, 0)
        self._in_menu = False
        self._on_hover(THEME.panel, 0)

    def config(self, **kwargs):
        if "state" in kwargs:
            state = kwargs.pop("state")
            self._state = state
            self._menu_button.config(state=tk.NORMAL, bg=THEME.panel)
        super().configure(**kwargs)

    configure = config

    def _update_button_text(self, clicked_var: tk.IntVar = None):
        if self._first_must_be and self.options:
            first_opt = self.options[0]
            if self._choices_vars[first_opt].get() == 0:
                self._choices_vars[first_opt].set(1)

        selected_list = self.get()
        if self._must_have_one and len(selected_list) == 0 and clicked_var:
            clicked_var.set(1)
            selected_list = self.get()

        if self._on_select:
            self._on_select(selected_list)

    def get(self) -> list[str]:
        return [name for name, var in self._choices_vars.items() if var.get() == 1]

    def add_option(self, option: str, checked: bool = True, sort_key: callable = None):
        """ Adds an option while the program runs (in order by sort_key, if given). Does nothing if it already exists"""
        if option in self._choices_vars:
            return
        position = len(self.options)
        if sort_key:
            position = next((i for i, o in enumerate(self.options) if sort_key(o) > sort_key(option)), position)
        var = tk.IntVar(value=1 if checked else 0)
        self.options.insert(position, option)
        self._menu.insert_checkbutton(  # +3: after "Select all", "Uncheck all" and the separator
            position + 3, label=option, variable=var, onvalue=1, offvalue=0,
            command=lambda: self._update_button_text(var)
        )
        self._choices_vars[option] = var


class DraggableItem(tk.Frame):
    """ Individual item used by DraggableItemManager, contains iteration number, a MessageBody's fields and a cross to delete it.

    Attributes:
        _manager (DraggableItemManager): manager which contains the item
        _bg (str): background color for the item
        _max_width (int): max width
        _entries (list[tk.Entry]): list of entries corresponding to each of the MessageBody's fields
        _text_vars (list[tk.StringVar]): list of strings containing the value of each field
        _msg_body (MessageBody): MessageBody to obtain fields
        _button_close (tk.Button): x button to delete the item
        _title (tk.Label): indicator of iteration number
    """
    def __init__(self, master, msg_body: MessageBody, manager: "DraggableItemManager",
                 it_n: int, bg: str = None, **kwargs):
        bg = bg or THEME.panel
        super().__init__(master, bd=0, bg=bg, **kwargs)
        self._manager: "DraggableItemManager" = manager
        self._bg: str = bg
        self._max_width: int = 0
        self._entries: list[tk.Entry] = []
        self._text_vars: list[tk.StringVar] = []
        self._msg_body: MessageBody = msg_body

        base_grid = tk.Frame(self, bd=0, background=bg)
        base_grid.grid(row=0, column=0, sticky="nw")
        top_grid = tk.Frame(base_grid, bd=0, background=bg)
        top_grid.grid(row=0, column=0, sticky="nw")

        self._button_close = tk.Button(
            top_grid, text="X", command=self._delete, bd=0,
            cursor="hand2", bg=self._bg, activebackground=self._bg
        )
        self._button_close.grid(row=0, column=1, padx=5, pady=5, sticky="ne")
        self._title = tk.Label(
            top_grid, text=f"Iteration {it_n}", font="Verdana 8 bold", background=bg
        )
        self._title.grid(row=0, column=0, padx=5, pady=5, sticky="nw")

        field_grid = tk.Frame(base_grid, background=bg, bd=0)
        field_grid.grid(row=1, column=0, sticky="nw", padx=5, pady=5)

        row_count = 0
        col_count = 0
        field_n = len(msg_body._fields_)
        for index, (field_name, field_type) in enumerate(msg_body._fields_):
            value = getattr(msg_body, field_name)
            if hasattr(field_type, "_length_"):
                value = value[0] if len(value) else 0  # arrays: first element (a c_char array of zeros reads as b"")
            tk.Label(
                field_grid, text=f"{field_name}: ", justify="left",
                anchor="w", background=bg
            ).grid(row=row_count, column=col_count, sticky="nw", padx=5, pady=5)
            self._text_vars.append(tk.StringVar())
            self._text_vars[-1].set(str(value))
            self._entries.append(
                tk.Entry(field_grid, width=5, textvariable=self._text_vars[-1])
            )
            self._entries[index].grid(
                row=row_count, column=col_count + 1, sticky="nw", padx=5, pady=5
            )
            self._text_vars[index].trace_add(
                "write", lambda *args, idx=index: self._on_entry_modify(index=idx)
            )
            row_len = self._get_row_width(field_grid, row_count)
            self._max_width = max(row_len, self._max_width)
            row_count += 1
            if field_n > 3 and row_count >= (field_n / 2):
                row_count = 0
                col_count += 2

        self.setup_bindings(self)
        self.bind("<Button-1>", self._on_start)
        self.bind("<B1-Motion>", self._on_drag)
        self.bind("<ButtonRelease-1>", self._on_drop)
        self.update_idletasks()

    def _on_entry_modify(self, index: int, *args):
        if 0 <= index < len(self._entries):
            self._entries[index].config(bg=THEME.modified)

    def setup_bindings(self, container: tk.Widget):
        stack = [container]
        while stack:
            curr_parent = stack.pop()
            for widget in curr_parent.winfo_children():
                if widget == self._button_close:
                    continue
                widget.bind("<Button-1>", self._on_start)
                widget.bind("<B1-Motion>", self._on_drag)
                widget.bind("<ButtonRelease-1>", self._on_drop)
                if widget.winfo_children():
                    stack.append(widget)

    def _get_row_width(self, widget: tk.Widget, row_n: int) -> int:
        widget.update_idletasks()
        total_rows, total_cols = widget.grid_size()
        if row_n > total_rows:
            return 0
        row_bbox = widget.grid_bbox(0, row_n, total_cols - 1, row_n)
        return row_bbox[2]

    def _on_start(self, event: tk.Event):
        self.config(bg=THEME.ghost, relief="flat")
        self._update_ui_style(bg=THEME.ghost, fg="#888888")
        self._button_close.config(bg=THEME.ghost, activebackground=THEME.ghost)
        self._manager.start_drag(self)

    def _on_drag(self, event: tk.Event):
        self._manager.drag_to(self, event.y_root)

    def _on_drop(self, event: tk.Event):
        self.config(bg=self._bg, relief="raised")
        self._update_ui_style(bg=self._bg, fg=THEME.fg)
        self._button_close.config(bg=self._bg, activebackground=self._bg)
        self._manager.end_drag()

    def _update_ui_style(self, bg: str, fg: str = None):
        stack = list(self.winfo_children())
        self.config(bg=bg)
        while stack:
            widget = stack.pop()
            if widget == self._button_close:
                continue
            try:
                curr_bg = widget.cget("background")
                if curr_bg != THEME.modified and curr_bg != THEME.error:
                    widget.config(bg=bg)
            except tk.TclError:
                pass
            if fg:
                try:
                    widget.config(fg=fg)
                except tk.TclError:
                    pass
            stack.extend(widget.winfo_children())

    def update_it_n(self, it_n: int):
        self._title.config(text=f"Iteration {it_n}")

    def _delete(self):
        self._manager.remove_item(self, update=True, reorder=True)

    def width(self) -> int:
        return self._max_width

    def entries(self) -> list[ttk.Entry]:
        return self._entries

    def msg_body(self) -> MessageBody:
        return self._msg_body


class DraggableItemManager(ScrollableFrame):
    """ Provides a ScrollableFrame where DraggableItems can be placed, removed, and rearranged.

    Attributes:
        items (list[DraggableItem]): list of placed DraggableItems
        _msg_body (MessageBody): body of message, used to instantiate new items
        _dest_function_fid (int): fid of destination function for tcp messages send button
        _max_iterations (int): max iterations given by MessageBody
        _last_scroll_time (float): used to calculate scroll
        _validate_msg_callback (callable): callback method used to validate a body's values
        _send_callback (callable): method called when user manually sends bodies
        _update_callback (callable): method called when field values for items are updated

    """

    def __init__(self, master: tk.Frame, msg_body: MessageBody, width: int, height: int,
                 validate_msg_callback: callable, send_callback: callable,
                 update_callback: callable, dest_fid_widget: ttk.Combobox = None,
                 history: list[MessageBody] = None, **kwargs):
        super().__init__(master, width, height, **kwargs)

        self._items: list[DraggableItem] = []
        self._msg_body: MessageBody = msg_body
        self._dest_fid_widget: ttk.Combobox = dest_fid_widget
        self._max_iterations: int = msg_body.MAX_IT
        self._last_scroll_time = 0
        self._validate_msg_callback: callable = validate_msg_callback
        self._send_callback: callable = send_callback
        self._update_callback: callable = update_callback
        self._order_changed: bool = False

        if history:
            for body in history:
                self._create_draggable_msg(body)
        else:
            self._create_draggable_msg()

    def appended_bodies(self) -> list[MessageBody]:
        """ The MessageBody of every iteration, in the order shown (each item keeps its own)"""
        return [item.msg_body() for item in self._items]

    def _notify_update(self):
        """ Tells the window that the iterations changed: counter, (+) button and the Function's message"""
        entries = [item.entries() for item in self._items]
        self._update_callback(len(self._items), self._max_iterations, entries, self._msg_body)

    def _create_draggable_msg(self, existing_body: MessageBody = None):
        if len(self._items) >= self._max_iterations:
            print(f"[INFO] Cannot add, max iterations ({self._max_iterations}) reached")
            return
        msg_body = existing_body if existing_body else self._msg_body.clone()
        item = DraggableItem(self.get_content_frame(), msg_body=msg_body, manager=self,
                             it_n=len(self._items) + 1, bg=THEME.panel)
        self._items.append(item)
        self._reorder_grid()
        self._notify_update()

    def _all_valid(self, log: bool) -> bool:
        """ Validates (and stores) the values of every iteration. Checks all of them, to mark every wrong field"""
        results = [self._validate_msg_callback(item.entries(), item.msg_body(), log=log) for item in self._items]
        return all(results)

    def validate_all_entries(self) -> bool:
        all_valid = self._all_valid(log=True)
        if all_valid and self._items:
            self._notify_update()
        return all_valid

    def clear(self):
        for item in self._items[:]:
            self.remove_item(item, reorder=False, update=False)
        self._reorder_grid()
        print(f"[INFO] Cleared values for {type(self._msg_body).__name__}")

    def send(self):
        if not self._items:
            print("[INFO] Nothing to send")
            return
        if not self._all_valid(log=False):
            return
        if self._dest_fid_widget and not self._dest_fid_widget.get():
            print("[ERROR] No destination FID: there is no other Function to send it to")
            return
        target_fid = int(self._dest_fid_widget.get()) if self._dest_fid_widget else None
        self._send_callback(self.appended_bodies(), target_fid)

    def remove_item(self, item: DraggableItem, reorder: bool = True, update: bool = True):
        if item not in self._items:
            return
        self._items.remove(item)
        item.destroy()
        if update:
            self._notify_update()
        if reorder:
            self._reorder_grid()
        if not self._items:  # there is always at least one iteration
            self._create_draggable_msg()

    def start_drag(self, msg_body_item: DraggableItem):
        msg_body_item.lift()

    def end_drag(self):
        """ Sends the new iteration order to the Function, only if the drag changed it"""
        if not self._order_changed:
            return
        self._order_changed = False
        self._notify_update()

    def drag_to(self, msg_body_item: DraggableItem, y_root: int):
        try:
            idx = self._items.index(msg_body_item)
        except ValueError:
            return

        now = time.time()
        canvas_y = y_root - self.canvas.winfo_rooty()
        canvas_h = self.canvas.winfo_height()
        scroll_threshold = 40

        if now - self._last_scroll_time > 0.02:
            top_frac, bot_frac = self.canvas.yview()
            step = 0.015
            if canvas_y < scroll_threshold and top_frac > 0:
                self.canvas.yview_moveto(top_frac - step)
                self._last_scroll_time = now
            elif canvas_y > canvas_h - scroll_threshold and bot_frac < 1.0:
                self.canvas.yview_moveto(top_frac + step)
                self._last_scroll_time = now

        # past the middle of the item above or below: swap with it
        if idx > 0 and y_root < self._middle_y(self._items[idx - 1]):
            self._swap(idx, idx - 1)
        elif idx < len(self._items) - 1 and y_root > self._middle_y(self._items[idx + 1]):
            self._swap(idx, idx + 1)

    @staticmethod
    def _middle_y(item: DraggableItem) -> int:
        return item.winfo_rooty() + item.winfo_height() // 2

    def _swap(self, i: int, j: int):
        self._items[i], self._items[j] = self._items[j], self._items[i]
        self._order_changed = True
        self._reorder_grid()

    def _reorder_grid(self):
        for i, msg in enumerate(self._items):
            msg.grid(row=i, column=0, sticky="ew", padx=10)
            msg.update_it_n(i + 1)


    def fill_from_csv(self, csv_text: str) -> bool:
        """Fill in the fields of one or more iterations. Returns False if the text or any value is wrong"""
        groups = re.findall(r"\(([^()]*)\)", csv_text)
        if not groups:
            groups = [csv_text]

        if len(groups) > self._max_iterations:
            print(
                f"[ERROR] You asked for {len(groups)} iterations but the maximum "
                f"for this message is {self._max_iterations}"
            )
            return False

        while len(self._items) < len(groups):
            self._create_draggable_msg()

        if not self._items:
            print("[INFO] There is no iteration to fill")
            return False

        for i, group_text in enumerate(groups):
            values = [v.strip() for v in group_text.split(",")]
            entries = self._items[i].entries()

            if len(values) != len(entries):
                print(
                    f"[ERROR] Iteration {i + 1}: expected {len(entries)} values "
                    f"separated by commas, {len(values)} were received"
                )
                return False

            for entry, value in zip(entries, values):
                entry.delete(0, tk.END)
                entry.insert(0, value)

        return self.validate_all_entries()


class MessagesConfigFrame(tk.LabelFrame):
    """ Creates a multi-page frame where Message config widgets are placed

    Attributes:
        _pages (list[tk.Frame]): list of pages in the widget
        _available_messages (list[MsgEntry]): one entry per Message: its body, its widget and its config pop-up state
        _existing_messages (list[str]): list of current messages on the MessageConfigFrame
        _current_page_idx (int): current page showing
        _max_msgs_per_page (int): max amount of Messages displaying per page
        _callbacks (dict[str, callable]): dictionary mapping action ("remove", "add"...) to a callback method, which executes on
            the Function associated to the Function pop-up where DraggableItemManager is placed
        _cls_dict (dict[str, MessageBody]): dictionary mapping Message name to MessageBody
        _open_popups (list[tk.Toplevel]): list of open Message config pop-up
        _msg_config_history (dict[str, list[MessageBody]]): maps Message name to a list of MessageBody iterations, used to ensure
            closing and reopening a Message config pop-up uses the previously modified values
        _main_grid (tk.Frame): frame where Messages are placed
        _bottom_grid (tk.Frame): frame where buttons are placed
    """


    @dataclass
    class MsgEntry:
        """ One Message of the frame: its body, its widget and its config pop-up state"""
        body: MessageBody
        widget: tk.LabelFrame = None
        popup: tk.Toplevel = None
        popup_open: bool = False
        manager: "DraggableItemManager" = None
        on_close: callable = None

    def __init__(self, master: tk.Frame, max_msgs_per_page: int, bd: int, text: str,
                 callbacks: dict[str, callable], mcast: bool = True, *args, **kwargs):
        super().__init__(master=master, bd=bd, text=text, *args, **kwargs)

        self._pages: list[tk.Frame] = []
        self._available_messages: list[MessagesConfigFrame.MsgEntry] = []
        self._existing_messages: list[str] = []
        self._current_page_idx: int = 0
        self._max_msgs_per_page: int = max_msgs_per_page
        self._callbacks: dict[str, callable] = callbacks
        self._cls_dict: dict[str, MessageBody] = MSG_NAME_CLS_MCAST_DICT if mcast else MSG_NAME_CLS_TCP_DICT
        self._open_popups: list[tk.Toplevel] = []
        self._msg_config_history: dict[str, list[MessageBody]] = {}
        self._main_grid: tk.Frame = tk.Frame(self)
        self._bottom_grid: tk.Frame = tk.Frame(self)

        self.grid_rowconfigure(0, weight=1)
        self.grid_rowconfigure(1, weight=0)
        self.grid_columnconfigure(0, weight=1)
        self._main_grid.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        self._bottom_grid.grid(row=1, column=0, sticky="ew", pady=10)
        self._bottom_grid.grid_columnconfigure(0, weight=1)
        self._bottom_grid.grid_columnconfigure(1, weight=1)
        self._bottom_grid.grid_columnconfigure(2, weight=1)

        self._create_nav_widgets()
        self._update_display()

    def _create_nav_widgets(self):
        self.button_prev = ttk.Button(self._bottom_grid, text="Previous", command=self._go_previous)
        self.button_prev.grid(row=0, column=0, sticky="w", padx=20)
        self.label_counter = tk.Label(self._bottom_grid, text="", font=("Verdana", 8, "bold"))
        self.label_counter.grid(row=0, column=1, sticky="ns")
        self.button_next = ttk.Button(self._bottom_grid, text="Next", command=self._go_next)
        self.button_next.grid(row=0, column=2, sticky="e", padx=20)

    def _update_display(self):
        if not self._pages:
            self.label_counter.config(text="0 / 0")
            self.button_prev.config(state="disabled")
            self.button_next.config(state="disabled")
            return

        for child in self._main_grid.grid_slaves(row=0, column=0):
            child.grid_forget()

        self._current_page_idx = max(0, min(self._current_page_idx, len(self._pages) - 1))
        active_page = self._pages[self._current_page_idx]
        active_page.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        total_pages = len(self._pages)
        self.label_counter.config(text=f"{self._current_page_idx + 1} / {total_pages}")
        self.button_prev.config(
            state="disabled" if self._current_page_idx == 0 else "normal"
        )
        self.button_next.config(
            state="disabled" if self._current_page_idx == total_pages - 1 else "normal"
        )

    def _add_new_msg(self, msg_name: str):
        message = self._cls_dict[msg_name]()
        self.add_msg(message)
        self._callbacks["add"](message)

    def add_msg(self, message: MessageBody, entry: "MessagesConfigFrame.MsgEntry" = None,
                iterations: list[MessageBody] = None):
        """ Adds a Message box to the last page. entry is given when the pages are rebuilt (keeps its pop-up state)"""
        msg_count = len(self._available_messages)
        msg_name = type(message).__name__
        if iterations:  # "Open msg config" starts with these iterations
            self._msg_config_history[msg_name] = [b.clone() for b in iterations]

        if msg_count % self._max_msgs_per_page == 0:
            self._add_page()

        page = self._pages[-1]
        next_row = msg_count // 3
        next_col = msg_count % 3

        msg_widget = tk.LabelFrame(
            page, bd=0, highlightbackground=THEME.border, highlightthickness=1
        )
        msg_widget.grid(row=next_row, column=next_col, sticky="nsew", padx=5, pady=5)
        name = tk.StringVar(value=self._format_message_name(msg_name))
        msg_label_name = tk.Label(
            msg_widget, textvariable=name, justify="center", anchor="center"
        )
        msg_label_name.grid(row=0, column=0, sticky="nsew", padx=5, pady=5)
        spacer = tk.Frame(msg_widget)
        spacer.grid(row=1, column=0, sticky="nsew")
        msg_buttons_grid = tk.LabelFrame(msg_widget, bd=0)
        msg_buttons_grid.grid(row=2, column=0, sticky="ew", padx=5, pady=5)
        msg_buttons_grid.columnconfigure(0, weight=1)
        msg_widget.rowconfigure(1, weight=1)
        msg_widget.rowconfigure(2, weight=0)
        msg_widget.columnconfigure(0, weight=1)

        if entry is None:
            entry = MessagesConfigFrame.MsgEntry(body=message)
        entry.widget = msg_widget
        self._available_messages.append(entry)
        config_button = ttk.Button(
            msg_buttons_grid,
            text="Open msg config",
            command=lambda e=entry: self._create_msg_popup(
                e, is_mcast=getattr(e.body, "RATE_HZ", None) is not None
            )
        )
        config_button.grid(row=1, column=0, sticky="ew", padx=5, pady=5)
        self._existing_messages.append(msg_name)
        self._update_display()

    def _remove_msg(self, msg_name: str):
        for i, entry in enumerate(self._available_messages):
            if msg_name == type(entry.body).__name__:
                if entry.popup_open and entry.on_close:
                    entry.on_close()
                self._msg_config_history.pop(msg_name, None)
                entry.widget.destroy()
                del self._available_messages[i]
                if msg_name in self._existing_messages:
                    self._existing_messages.remove(msg_name)
                self._callbacks["remove"](msg_name, getattr(entry.body, "RATE_HZ", None) is None)
                break
        else:
            return

        self._rebuild_pages()

    def _rebuild_pages(self):
        remaining = list(self._available_messages)
        previous_page_idx = self._current_page_idx

        for page in self._pages:
            page.destroy()
        self._pages = []
        self._available_messages = []
        self._existing_messages = []
        self._current_page_idx = 0

        for entry in remaining:
            self.add_msg(entry.body, entry)

        if self._pages:
            self._current_page_idx = min(previous_page_idx, len(self._pages) - 1)  # stay on the same page
        else:
            self._current_page_idx = 0
        self._update_display()

    def update_selection(self, selection: list[str]):
        to_remove = set(self._cls_dict.keys()) - set(selection)
        for msg_name in to_remove:
            self._remove_msg(msg_name)
        for msg_name in selection:
            if msg_name not in self._existing_messages:
                self._add_new_msg(msg_name)

    def _create_msg_popup(self, entry: "MessagesConfigFrame.MsgEntry", is_mcast: bool = True):
        def _on_close():
            entry.popup_open = False
            if entry.popup in self._open_popups:
                self._open_popups.remove(entry.popup)
            if entry.manager is not None:  # None if building the window failed: there is nothing to keep
                self._msg_config_history[msg_name] = entry.manager.appended_bodies()
            entry.popup.destroy()

        msg_name = type(entry.body).__name__

        if entry.popup_open:
            entry.popup.lift()
            return

        entry.popup = tk.Toplevel()
        entry.popup.protocol("WM_DELETE_WINDOW", _on_close)
        entry.on_close = _on_close
        entry.popup.title(f"{msg_name} configuration")
        entry.popup.resizable(False, False)
        entry.popup_open = True
        self._open_popups.append(entry.popup)

        entry.manager = self._build_msg_popup(entry.popup, msg_name, entry.body, is_mcast)

        offset = (len(self._open_popups) - 1) * WINDOWS_CASCADE_OFFSET
        place_window(entry.popup, MSG_CONFIG_WINDOWS_POS[0] + offset, MSG_CONFIG_WINDOWS_POS[1] + offset)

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

    def _update_msg_body_it(self, it_n: int, max_it: int,
                            iteration_list: list[tk.Entry], msg_body: MessageBody,
                            label_it: tk.Label, add_button: ttk.Button):
        self._update_button_label(it_n, max_it, label_it, add_button)
        msg_body_it = []
        field_names = [name for name, _ in msg_body._fields_]
        for entries in iteration_list:
            if not self._validate_msg_fields(entries, msg_body):
                return  # keep the Function's previous (valid) values
            values = [int(entry.get()) for entry in entries]
            msg_body_it.append(msg_body.__class__(**dict(zip(field_names, values))))
        if msg_body_it:
            self._callbacks["update"](msg_body_it)

    def _update_button_label(self, it_n: int, max_it: int,
                             label_it: tk.Label, add_button: ttk.Button):
        label_it.config(text=f"{it_n}/{max_it}")
        if it_n == max_it:
            add_button.config(state="disabled")
        else:
            add_button.config(state="normal")

    def _modify_msg(self, entries: list[ttk.Entry], msg_body: MessageBody, log: bool = True) -> bool:
        if not self._validate_msg_fields(entries, msg_body):
            return False
        for i, (field_name, _) in enumerate(msg_body._fields_):
            entry_val = int(entries[i].get())
            setattr(msg_body, field_name, entry_val)
        if log:
            print(f"[INFO] Updated value for {type(msg_body).__name__}")
        return True

    def _validate_msg_fields(self, entries: list[ttk.Entry], msg_body: MessageBody) -> bool:
        valid_input = True
        for i, (field_name, field_type) in enumerate(msg_body._fields_):
            entry = entries[i]
            try:
                entry_val = int(entry.get())
                limits = field_limits(field_type)
                if limits and limits["min"] <= entry_val <= limits["max"]:
                    entry.config(bg=THEME.field)
                elif limits:
                    entry.config(bg=THEME.error)
                    print(
                        f"[ERROR] {field_name} not in range "
                        f"{limits['min']}, {limits['max']}"
                    )
                    valid_input = False
                else:
                    entry.config(bg=THEME.field)
            except Exception:
                print("[ERROR] Value must be a number")
                entry.config(bg=THEME.error)
                valid_input = False
        return valid_input

    def close_all_popups(self):
        for entry in list(self._available_messages):
            if entry.popup_open and entry.on_close:
                entry.on_close()

    def _add_page(self):
        self._pages.append(tk.Frame(self._main_grid))

    def _go_next(self):
        if self._current_page_idx < len(self._pages) - 1:
            self._current_page_idx += 1
            self._update_display()

    def _go_previous(self):
        if self._current_page_idx > 0:
            self._current_page_idx -= 1
            self._update_display()

    def _format_message_name(self, name: str):
        words = re.findall(r"[A-Z][a-z]*", name)
        if not words:
            return ""

        lines = []
        current_line = words[0]
        for next_word in words[1:]:
            if len(current_line) + len(next_word) + 1 <= 20:
                current_line += " " + next_word
            else:
                lines.append(current_line)
                current_line = next_word
        lines.append(current_line)
        return "\n".join(lines)
