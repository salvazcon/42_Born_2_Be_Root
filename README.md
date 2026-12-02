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
