# ctypes limits
@dataclass(frozen=True)
class Limits:
    """ Valid range of a ctypes field: min <= value <= max"""
    min: int
    max: int

    def contains(self, value: int) -> bool:
        return self.min <= value <= self.max

CTYPES_LIMITS = {
    ctypes.c_uint8: Limits(0, 255),
    ctypes.c_char: Limits(0, 255),
    ctypes.c_uint16: Limits(0, 65535),
    ctypes.c_uint32: Limits(0, 4294967295),
    ctypes.c_int8: Limits(-128, 127),
    ctypes.c_int16: Limits(-32768, 32767),
    ctypes.c_int32: Limits(-2147483648, 2147483647)
}

def field_limits(field_type) -> Limits | None:
    """ Limits of a ctypes field type (an array field: of its elements), None if it has no limits"""
    return CTYPES_LIMITS.get(field_type._type_ if hasattr(field_type, "_length_") else field_type)
