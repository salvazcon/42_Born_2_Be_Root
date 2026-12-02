"""
self_test.py

Automatic test of the NDAS Simulator: opens the real program, clicks through it and checks that everything works.
Run it from the Simulator folder (the one that has src/, scenarios/ and tools/):

    python tools/self_test.py              -> uses the viewer set in Constants.USE_NEW_MSG_VIEWER
    python tools/self_test.py new          -> new Rx Message viewer (MessageViewer)
    python tools/self_test.py old          -> old Rx Message viewer (MessageDisplayer)

It prints every check as PASS / FAIL / SKIP and a summary at the end. It takes about 30 seconds and the windows
open and close on their own: do not touch them while it runs. Nothing is written in the project: the scenarios it
needs are created in a temporary folder.
"""
import json
import os
import socket
import sys
import tempfile
import time
import traceback
import tkinter as tk
from pathlib import Path
from tkinter import ttk

SRC = Path(__file__).resolve().parent.parent / "src"
sys.path.insert(0, str(SRC))  # also in the child processes of the Functions (multiprocessing re-imports this file)
os.chdir(SRC)

GREEN, RED, YELLOW, RESET = "\033[92m", "\033[91m", "\033[93m", "\033[0m"
if sys.platform == "win32":
    os.system("")  # enables the colours in the Windows console


class Tester:
    def __init__(self, viewer: str | None):
        import tkinter.messagebox as mb
        import tkinter.filedialog as fd
        # popups answered on their own, so the test never waits for a click
        mb.askyesno = lambda *a, **k: True
        mb.askyesnocancel = lambda *a, **k: False
        for name in ("showinfo", "showwarning", "showerror"):
            setattr(mb, name, lambda title="", msg="", **k: print(f"        (popup) {title}: {str(msg).splitlines()[0]}"))
        self.fd = fd
        if sys.platform != "win32":
            tk.Wm.iconbitmap = lambda *a, **k: None  # the .ico only loads on Windows

        import Constants as C
        if viewer:
            C.USE_NEW_MSG_VIEWER = viewer == "new"
        import Messages as M
        for msgs in C.STARTING_MSGS_MAP.values():  # only messages that exist in Messages.py
            msgs[:] = [m for m in msgs if m in M.MSG_NAME_CLS_ALL_DICT]
        import Application as A
        import Scenario as S
        import Widgets as W
        self.C, self.M, self.A, self.S, self.W = C, M, A, S, W
        self.app = A.Application()
        self.app.report_callback_exception = self._tk_error
        self.results: list[tuple[str, str, str]] = []
        self.tmp = Path(tempfile.mkdtemp(prefix="ndas_test_"))
        names = [n for n in self.app._functions if n != "DataLoader"]
        self.a, self.b = names[0], names[1]  # two regular Functions (CMDS and RWR)

    # ------------------------------------------------------------------------------------------------ helpers
    def _tk_error(self, *exc):
        traceback.print_exception(*exc)
        self.results.append(("FAIL", "error inside a Tk callback", str(exc[1])))

    def check(self, name: str, ok: bool, detail: str = ""):
        status = "PASS" if ok else "FAIL"
        self.results.append((status, name, detail))
        colour = GREEN if ok else RED
        print(f"  {colour}[{status}]{RESET} {name}" + (f"  ({detail})" if detail else ""))

    def skip(self, name: str, why: str):
        self.results.append(("SKIP", name, why))
        print(f"  {YELLOW}[SKIP]{RESET} {name}  ({why})")

    def settle(self, ms: int = 300):
        end = time.time() + ms / 1000
        while time.time() < end:
            self.app.update()
            time.sleep(0.01)

    def fn(self, name):
        return self.app._functions[name]

    def wd(self, name):
        return self.app._function_widgets[name]

    def running(self, name) -> bool:
        proc = self.app._running_processes.processes.get(name)
        return bool(proc and proc.is_alive())

    def rx(self, name):
        return list(self.app._function_histories[name].rx)

    def tx(self, name):
        return list(self.app._function_histories[name].tx)

    @staticmethod
    def find(widget, cls, acc=None):
        acc = [] if acc is None else acc
        for child in widget.winfo_children():
            if isinstance(child, cls):
                acc.append(child)
            Tester.find(child, cls, acc)
        return acc

    def section(self, title: str):
        print(f"\n{title}")

    def run_step(self, title: str, step):
        """ Runs one group of checks; an unexpected error fails that group and the test goes on"""
        self.section(title)
        try:
            step()
        except Exception as e:
            traceback.print_exc()
            self.check(f"{title}: no unexpected errors", False, f"{type(e).__name__}: {e}")

    # ------------------------------------------------------------------------------------------------ steps
    def step_windows(self):
        for name in (self.a, self.b):
            self.app._create_function_popup(self.fn(name))
            self.settle()
            self.check(f"{name} window opens", self.wd(name).popup_open)

    def step_start(self):
        popup = self.wd(self.b).popup
        popup.focus_force()
        self.settle(100)
        popup.event_generate("<Control-q>", when="tail")  # from a Function window: bind_all
        self.settle(3000)
        for name in (self.a, self.b):
            self.check(f"Ctrl+Q starts {name}", self.running(name))

    def step_traffic(self):
        for name in (self.a, self.b):
            sent = {type(m.bodies[0]).__name__ for m in self.tx(name)}
            self.check(f"{name} sends its Discovery", "DiscoveryMessage" in sent, f"{len(self.tx(name))} sent")
        fid_a = self.fn(self.a).fid
        got = any(m.header.function_id == fid_a for m in self.rx(self.b))
        self.check(f"{self.b} receives the multicast of {self.a}", got,
                   "" if got else "check DEBUG_SUBSCRIBE_LISTS / the network interface")

    def step_commands(self):
        self.app._change_status(self.fn(self.a), "Fail")
        self.settle(1000)
        fid_a = self.fn(self.a).fid
        disc = [m for m in self.rx(self.b)
                if type(m.bodies[0]).__name__ == "DiscoveryMessage" and m.header.function_id == fid_a]
        if disc:
            self.check("status change reaches the network", disc[-1].bodies[0].status == self.C.Status.FAIL.value,
                       f"status {disc[-1].bodies[0].status}")
        else:
            self.skip("status change reaches the network", f"{self.b} does not receive {self.a}")
        self.app._change_status(self.fn(self.a), "Fully Op.")

        self.app._send_command(self.a, "set_block", {"block": True, "direction": "tx"})
        self.settle(300)
        n0 = len(self.app._function_histories[self.a].tx)
        self.settle(700)
        n1 = len(self.app._function_histories[self.a].tx)
        self.check("Block tx stops sending", n1 == n0, f"{n1 - n0} sent while blocked")
        self.app._send_command(self.a, "set_block", {"block": False, "direction": "tx"})
        self.settle(700)
        self.check("Unblock tx sends again", len(self.app._function_histories[self.a].tx) > n1)

    def step_tcp(self):
        tcp_classes = list(self.M.MSG_NAME_CLS_TCP_DICT.values())
        if not tcp_classes:
            self.skip("TCP messages", "there is no TCP message in Messages.py")
            return
        cls = tcp_classes[0]
        fid_b, fid_a = self.fn(self.b).fid, self.fn(self.a).fid
        r0 = len(self.rx(self.b))
        self.app._function_popup[self.a]._send([cls()], fid_b)
        self.settle(1000)
        got = [m for m in self.rx(self.b)[r0:] if type(m.bodies[0]) is cls]
        self.check(f"TCP {self.a} -> {self.b} ({cls.__name__})", len(got) == 1, f"{len(got)} received")
        r0 = len(self.rx(self.a))
        self.app._function_popup[self.a]._send([cls()], fid_a)
        self.settle(600)
        self.check("a Function can't send TCP to itself",
                   not any(type(m.bodies[0]) is cls for m in self.rx(self.a)[r0:]))
        fids = self.app.known_fids()
        self.check("known FIDs include both Functions", str(fid_a) in fids and str(fid_b) in fids, str(fids))

    def step_viewers(self):
        viewer = self.wd(self.b).rx_msg_displayer
        expected = "MessageViewer" if self.C.USE_NEW_MSG_VIEWER else "MessageDisplayer"
        self.check(f"Rx Message viewer is {expected}", type(viewer).__name__ == expected, type(viewer).__name__)
        self.settle(300)
        self.check("viewer shows the received messages", len(viewer.history()) > 0, f"{len(viewer.history())} msgs")
        panel = self.wd(self.a).msg_emission_panel
        panel._sent_msgs_popup()
        self.settle(500)
        self.check("Open sent window shows the sent messages", len(panel._sent_msg_displayer.history()) > 0,
                   f"{len(panel._sent_msg_displayer.history())} msgs")

    def step_msg_config(self):
        panel = self.wd(self.a).msg_emission_panel
        frame = panel._mcast_msgs
        msg = next((m for m in frame._available_messages if type(m.body).__name__ == "DiscoveryMessage"),
                   frame._available_messages[0])
        frame._create_msg_popup(msg, is_mcast=True)
        self.settle()
        manager = msg.manager
        self.check(f"Open msg config ({type(msg.body).__name__}) opens", manager is not None)
        if manager is None:
            return
        body = manager.appended_bodies()[0]
        entries = manager._items[0].entries()
        # a field with a range: 0 must be valid and the maximum + 1 must not
        idx = next((i for i, (_, t) in enumerate(body._fields_) if self.W.field_limits(t)), None)
        if idx is None:
            self.skip("range check of the fields", "the message has no field with limits")
        else:
            limits = self.W.field_limits(body._fields_[idx][1])
            values = [e.get() for e in entries]
            entries[idx].delete(0, tk.END)
            entries[idx].insert(0, str(limits["min"]))
            self.check("a valid value is accepted (not red)", frame._validate_msg_fields(entries, body))
            entries[idx].delete(0, tk.END)
            entries[idx].insert(0, str(limits["max"] + 1))
            ok = not frame._validate_msg_fields(entries, body) and entries[idx].cget("bg") == self.W.THEME.error
            self.check("a value out of range is rejected (red)", ok, f"{body._fields_[idx][0]} = {limits['max'] + 1}")
            entries[idx].delete(0, tk.END)
            entries[idx].insert(0, "abc")
            self.check("letters are rejected", not frame._validate_msg_fields(entries, body))
            for entry, value in zip(entries, values):
                entry.delete(0, tk.END)
                entry.insert(0, value)
        n_fields = len(body._fields_)
        good = "(" + ", ".join(["0"] * n_fields) + ")"
        self.check("Fill in with the right number of values works", manager.fill_from_csv(good))
        self.check("Fill in with a wrong number of values fails", not manager.fill_from_csv("(1)"))
        msg.on_close()
        self.settle()
        self.check("msg config window closes", not msg.popup_open)

    def step_dark_mode(self):
        self.app._toggle_dark_mode()
        self.settle(400)
        self.app._toggle_dark_mode()
        self.settle(300)
        self.check("dark mode on and off with every window open", True)

    def step_ati(self):
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            sock.bind((self.C.ATI_DST_IP, self.C.ATI_DST_PORT))
            sock.settimeout(1)
        except OSError as e:
            self.skip("3ATI buttons", f"port {self.C.ATI_DST_PORT} in use (is the 3ATI display open?): {e}")
            return
        try:
            self.app._open_display_buttons()
            self.settle()
            popup = self.app._display_buttons_popup
            popup._press(4)
            try:
                data = sock.recv(64)
                self.check("3ATI button sends its datagram", len(data) > 0, f"{len(data)} bytes")
            except socket.timeout:
                self.check("3ATI button sends its datagram", False, "nothing received")
            popup._on_close()
        finally:
            sock.close()

    def step_editor(self):
        self.app._create_data_file_editor_popup()
        self.settle()
        editor = self.app._data_file_editor
        self.check("Data File Editor opens", editor is not None and editor.winfo_exists())
        if not editor:
            return
        editor.editor._text_area.focus_force()
        editor.editor._text_area.event_generate("<Control-s>", when="tail")  # no file: "Nothing to save"
        self.settle(200)
        self.check("Ctrl+S without a file does not fail", True)
        editor.destroy()
        self.settle()

    def step_scenarios(self):
        path = self.tmp / "scenario.json"
        json.dump({"name": "self test", "functions": {
            self.a: {"status": "Degraded Fault", "start": True,
                     "messages": {"DiscoveryMessage": [{"validity": 1, "mode": 2}]}},
            self.b: {"start": True}}}, open(path, "w"))
        ok = self.app.run_scenario_file(path, confirm=False)
        self.settle(3000)
        self.check("scenario loads and applies", ok)
        body = self.fn(self.a)._function_msgs_mcast.get("DiscoveryMessage", [None])[0]
        self.check("scenario sets the message values", body is not None and (body.validity, body.mode) == (1, 2))
        self.check("scenario starts the Functions", self.running(self.a) and self.running(self.b))

        path.write_text('{"functions": {"NOPE": {}, "%s": {"status": "nope", "messages": {"Nope": {}}}}}' % self.a)
        try:
            self.S.load_scenario(path, known_functions=list(self.app._functions))
            self.check("a wrong scenario is rejected", False, "it was accepted")
        except self.S.ScenarioError as e:
            n = str(e).count("\n- ")
            self.check("a wrong scenario is rejected listing every error", n >= 3, f"{n} errors")

        raw = self.tmp / "raw.json"
        disc = self.fn(self.a)._function_msgs_mcast["DiscoveryMessage"]
        header = self.M.MessageHeader(
            msg_version_id=self.M.msg_version_id_builder(msg_version=1, msg_id=type(disc[0]).MSG_ID),
            function_id=self.fn(self.a).fid, msg_seq_number=0, ts_seconds=0, ts_fractional=0,
            single_it_len=len(bytes(disc[0])), number_of_it=len(disc))
        payload = repr(bytes(self.M.Message(header=header, bodies=disc)))
        raw.write_text('{"functions": {"%s": {"messages": {"DiscoveryMessage": {"raw_bytes": '
                       '[{"name": "test", "bytes": "%s"}]}}}}}' % (self.a, payload))
        try:
            sc = self.S.load_scenario(raw, known_functions=list(self.app._functions))
            same = bytes(sc.functions[0].messages[0].bodies[0]) == bytes(disc[0])
            self.check("raw_bytes pasted as printed are read back the same", same)
        except Exception as e:
            self.check("raw_bytes pasted as printed are read back the same", False, str(e).splitlines()[0])

    def step_restart(self):
        popup = self.wd(self.b).popup
        popup.geometry("+700+200")
        self.settle()
        fid = self.fn(self.b).fid
        self.app._restart_function(self.b)
        self.settle(800)
        geometry = self.wd(self.b).popup.geometry().split("+", 1)[1]
        self.check("Restart keeps the window position", geometry == "700+200", geometry)
        self.check("Restart keeps the FID", self.fn(self.b).fid == fid)
        self.check("Restart leaves the Function stopped", not self.running(self.b))

    def step_close(self):
        self.app.close_all_functions(None)
        self.settle(500)
        self.check("Close all closes every Function window",
                   not any(w.popup_open for w in self.app._function_widgets.values()))

    # ------------------------------------------------------------------------------------------------ run
    def run(self):
        viewer = "new" if self.C.USE_NEW_MSG_VIEWER else "old"
        print(f"NDAS Simulator self test  (Functions {self.a} and {self.b}, {viewer} viewer)")
        steps = [
            ("Windows", self.step_windows),
            ("Start (Ctrl+Q)", self.step_start),
            ("Multicast traffic", self.step_traffic),
            ("Commands while running", self.step_commands),
            ("TCP", self.step_tcp),
            ("Viewers", self.step_viewers),
            ("Msg config", self.step_msg_config),
            ("Dark mode", self.step_dark_mode),
            ("3ATI display buttons", self.step_ati),
            ("Data File Editor", self.step_editor),
            ("Scenarios", self.step_scenarios),
            ("Restart", self.step_restart),
            ("Close all", self.step_close),
        ]
        for title, step in steps:
            self.run_step(title, step)

        passed = sum(1 for r in self.results if r[0] == "PASS")
        failed = [r for r in self.results if r[0] == "FAIL"]
        skipped = sum(1 for r in self.results if r[0] == "SKIP")
        print("\n" + "=" * 70)
        print(f"{GREEN}{passed} passed{RESET}, {RED if failed else GREEN}{len(failed)} failed{RESET}, "
              f"{YELLOW}{skipped} skipped{RESET}")
        for _, name, detail in failed:
            print(f"  {RED}FAIL{RESET} {name}" + (f"  ({detail})" if detail else ""))
        print("=" * 70)
        self.app.close_window()
        return not failed


def main():
    viewer = sys.argv[1] if len(sys.argv) > 1 and sys.argv[1] in ("new", "old") else None
    tester = Tester(viewer)
    result = {}
    tester.app.after(500, lambda: result.setdefault("ok", tester.run()))
    tester.app.mainloop()
    sys.exit(0 if result.get("ok") else 1)


if __name__ == "__main__":  # required on Windows: the Function processes re-import this file
    main()
