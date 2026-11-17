# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link

def _parse_raw_bytes(entries, where: str, errors: list) -> list[tuple[str, bytes]]:
    """ raw_bytes: one entry per iteration, each {"name": "...", "bytes": "b'...'"} (a plain "b'...'" also works).
    The name says what that configuration is and appears in the error messages"""
    payloads = []
    for i, entry in enumerate(entries if isinstance(entries, list) else [entries]):
        if isinstance(entry, str):
            entry = {"bytes": entry}
        if not isinstance(entry, dict) or not isinstance(entry.get("bytes"), str):
            errors.append(f"{where}: raw_bytes[{i}] must be {{\"name\": \"...\", \"bytes\": \"b'...'\"}}")
            continue
        label = f"raw_bytes[{i}] '{entry['name']}'" if entry.get("name") else f"raw_bytes[{i}]"
        try:
            data = ast.literal_eval(entry["bytes"].strip())  # only reads the literal, nothing is executed
        except (ValueError, SyntaxError):
            data = None
        if not isinstance(data, bytes):
            errors.append(f"{where}: {label} is not a bytes value like b'\\x19%\\x06...'")
            continue
        payloads.append((label, data))
    return payloads
