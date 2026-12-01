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
