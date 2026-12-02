        function.set_starting_msgs(STARTING_MSGS_MAP[name])
        return function

    @staticmethod
    def _empty_widgets() -> dict:
        """ Widgets of a Function whose window is not open"""
        return {
            "status_text": None, "condition": None, "function_id_text_gui": None,
            "popup": None, "popup_open": False, "msg_emission_panel": None,
            "rx_msg_displayer": None,
        }

    @staticmethod
    def _empty_histories() -> dict[str, deque]:
        """ rx/tx messages of a Function: keeps the last MAX_HISTORY, the oldest one is dropped on its own"""
        return {"rx": deque(maxlen=MAX_HISTORY), "tx": deque(maxlen=MAX_HISTORY)}

    def _poll_event_queues(self):
