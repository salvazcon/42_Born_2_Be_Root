# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link


# "b'...'" written in a JSON string exactly as Python prints it (with single backslashes, invalid in JSON)
_BYTES_IN_JSON = re.compile(r"\"(b'(?:[^'\\\n]|\\.)*')\"")


def _escape_bytes_for_json(match: re.Match) -> str:
    """ Lets the b'...' of raw_bytes be pasted as printed (b'\\x19%...'): escapes its backslashes and quotes for JSON"""
    return '"' + match.group(1).replace("\\", "\\\\").replace('"', '\\"') + '"'
