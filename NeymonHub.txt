import os
import random

SRC_PATH = r"C:\Users\ADMIN\.gemini\antigravity\brain\06cb06b5-3fcd-4881-bddf-12ce0dbaf013\scratch\v68.lua"
OUT_PATH = r"C:\Users\ADMIN\.gemini\antigravity\brain\06cb06b5-3fcd-4881-bddf-12ce0dbaf013\scratch\neymon_hub_obf.lua"


def strip_comments_preserve_lines(src: str) -> str:
    """Strip Luau comments cleanly while preserving strings, line breaks, and token spacing."""
    out = []
    i, n = 0, len(src)
    while i < n:
        c = src[i]
        # Long bracket string [[...]] or [=[...]=]
        if c == "[":
            eq = 0
            j = i + 1
            while j < n and src[j] == "=":
                eq += 1
                j += 1
            if j < n and src[j] == "[":
                close = "]" + ("=" * eq) + "]"
                end = src.find(close, j + 1)
                if end == -1:
                    out.append(src[i:])
                    break
                out.append(src[i : end + len(close)])
                i = end + len(close)
                continue
        # Quoted strings "..." or '...'
        if c in ('"', "'"):
            q = c
            j = i + 1
            while j < n:
                if src[j] == "\\":
                    j += 2
                elif src[j] == q:
                    j += 1
                    break
                else:
                    j += 1
            out.append(src[i:j])
            i = j
            continue
        # Comments --[[...]] / --[=[...]=] / --...
        if src[i : i + 2] == "--":
            if i + 2 < n and src[i + 2] == "[":
                eq = 0
                j = i + 3
                while j < n and src[j] == "=":
                    eq += 1
                    j += 1
                if j < n and src[j] == "[":
                    close = "]" + ("=" * eq) + "]"
                    end = src.find(close, j + 1)
                    if end == -1:
                        break
                    newlines = src[i : end + len(close)].count("\n")
                    if newlines:
                        out.append("\n" * newlines)
                    i = end + len(close)
                    continue
            end = src.find("\n", i)
            if end == -1:
                break
            i = end
            continue
        out.append(c)
        i += 1

    cleaned_lines = []
    for line in "".join(out).splitlines():
        s = line.strip()
        if s:
            cleaned_lines.append(s)
    return "\n".join(cleaned_lines) + "\n"


def check_luau_structure(src: str, label: str):
    i, n = 0, len(src)
    parens = braces = brackets = 0
    tokens = []
    while i < n:
        c = src[i]
        if c in " \t\r\n":
            i += 1
            continue
        if c == "[":
            eq = 0
            j = i + 1
            while j < n and src[j] == "=":
                eq += 1
                j += 1
            if j < n and src[j] == "[":
                close = "]" + ("=" * eq) + "]"
                end = src.find(close, j + 1)
                i = n if end == -1 else end + len(close)
                continue
        if c in ('"', "'"):
            q = c
            i += 1
            while i < n:
                if src[i] == "\\":
                    i += 2
                elif src[i] == q:
                    i += 1
                    break
                else:
                    i += 1
            continue
        if src[i : i + 2] == "--":
            end = src.find("\n", i)
            i = n if end == -1 else end
            continue
        if c == "(":
            parens += 1
            tokens.append("(")
        elif c == ")":
            parens -= 1
            tokens.append(")")
        elif c == "{":
            braces += 1
            tokens.append("{")
        elif c == "}":
            braces -= 1
            tokens.append("}")
        elif c == "[":
            brackets += 1
            tokens.append("[")
        elif c == "]":
            brackets -= 1
            tokens.append("]")
        elif c.isalpha() or c == "_":
            j = i
            while j < n and (src[j].isalnum() or src[j] == "_"):
                j += 1
            tokens.append(src[i:j])
            i = j
            continue
        i += 1
    assert parens == 0 and braces == 0 and brackets == 0, f"{label}: unbalanced parens={parens} braces={braces} brackets={brackets}"
    print(f"[{label}] OK | Bytes={len(src)} | Parens/Braces/Brackets=0")


def custom_b64_encode(data: bytes, alphabet: str) -> str:
    res = []
    n = len(data)
    i = 0
    while i < n:
        b0 = data[i]
        b1 = data[i + 1] if i + 1 < n else 0
        b2 = data[i + 2] if i + 2 < n else 0
        triple = (b0 << 16) | (b1 << 8) | b2
        res.append(alphabet[(triple >> 18) & 63])
        res.append(alphabet[(triple >> 12) & 63])
        res.append(alphabet[(triple >> 6) & 63] if i + 1 < n else "=")
        res.append(alphabet[triple & 63] if i + 2 < n else "=")
        i += 3
    return "".join(res)


def gen_ident(rng: random.Random, used: set, length: int = 12) -> str:
    first = "lI_"
    rest = "lI10_"
    while True:
        name = rng.choice(first) + "".join(rng.choice(rest) for _ in range(length - 1))
        if name not in used and not name.isdigit():
            used.add(name)
            return name


def main():
    raw_src = open(SRC_PATH, "rb").read().decode("utf-8")
    stripped = strip_comments_preserve_lines(raw_src)
    check_luau_structure(stripped, "StrippedSource")

    rng = random.Random(20261216)
    base_alpha = list("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/")
    rng.shuffle(base_alpha)
    alphabet = "".join(base_alpha)

    key = [rng.randint(17, 241) for _ in range(64)]
    raw_bytes = stripped.encode("utf-8")
    enc_bytes = bytes(
        (b + key[idx % len(key)] + ((idx * 13 + 7) % 256)) % 256
        for idx, b in enumerate(raw_bytes)
    )

    b64 = custom_b64_encode(enc_bytes, alphabet)

    # Split into shuffled chunks
    chunk_size = 900
    raw_chunks = [b64[i : i + chunk_size] for i in range(0, len(b64), chunk_size)]
    order = list(range(len(raw_chunks)))
    rng.shuffle(order)

    # inv_map[orig_idx] = shuffled_slot_idx (1-based for Lua)
    shuffled_chunks = [None] * len(raw_chunks)
    lua_order = [0] * len(raw_chunks)
    for slot_idx, orig_idx in enumerate(order):
        shuffled_chunks[slot_idx] = raw_chunks[orig_idx]
        lua_order[orig_idx] = slot_idx + 1

    used = {"local", "function", "end", "if", "then", "else", "for", "do", "in", "return", "while", "not", "and", "or", "true", "false", "nil"}
    v_alpha = gen_ident(rng, used)
    v_map = gen_ident(rng, used)
    v_key = gen_ident(rng, used)
    v_chunks = gen_ident(rng, used)
    v_order = gen_ident(rng, used)
    v_buf = gen_ident(rng, used)
    v_s = gen_ident(rng, used)
    v_out = gen_ident(rng, used)
    v_idx = gen_ident(rng, used)
    v_klen = gen_ident(rng, used)
    v_acc = gen_ident(rng, used)
    v_bits = gen_ident(rng, used)
    v_ch = gen_ident(rng, used)
    v_val = gen_ident(rng, used)
    v_pos = gen_ident(rng, used)
    v_fn = gen_ident(rng, used)
    v_err = gen_ident(rng, used)

    key_lit = ",".join(str(k) for k in key)
    order_lit = ",".join(str(x) for x in lua_order)
    chunks_lit = ",".join(f'"{c}"' for c in shuffled_chunks)

    obf_lines = [
        "-- NEYMON HUB v8.0 | Protected Build",
        "do",
        f'local {v_alpha}="{alphabet}"',
        f"local {v_map}={{}}",
        f"for {v_idx}=1,#{v_alpha} do {v_map}[string.byte({v_alpha},{v_idx})]={v_idx}-1 end",
        f"local {v_key}={{{key_lit}}}",
        f"local {v_order}={{{order_lit}}}",
        f"local {v_chunks}={{{chunks_lit}}}",
        f"local {v_buf}={{}}",
        f"for {v_idx}=1,#{v_order} do {v_buf}[{v_idx}]={v_chunks}[{v_order}[{v_idx}]] end",
        f"local {v_s}=table.concat({v_buf})",
        f"local {v_out}={{}}",
        f"local {v_acc},{v_bits},{v_pos},{v_klen}=0,0,0,#{v_key}",
        f"for {v_idx}=1,#{v_s} do",
        f"local {v_ch}=string.byte({v_s},{v_idx})",
        f"if {v_ch}~=61 then",
        f"local {v_val}={v_map}[{v_ch}]",
        f"if {v_val} then",
        f"{v_acc}={v_acc}*64+{v_val}",
        f"{v_bits}={v_bits}+6",
        f"if {v_bits}>=8 then",
        f"{v_bits}={v_bits}-8",
        f"local {v_fn}=math.floor({v_acc}/(2^{v_bits}))%256",
        f"{v_acc}={v_acc}%(2^{v_bits})",
        f"local {v_err}=({v_fn}-{v_key}[({v_pos}%{v_klen})+1]-(({v_pos}*13+7)%256))%256",
        f"{v_pos}={v_pos}+1",
        f"{v_out}[{v_pos}]=string.char({v_err})",
        "end",
        "end",
        "end",
        "end",
        f"local {v_fn},{v_err}=(loadstring or load)(table.concat({v_out}))",
        f'if not {v_fn} then error("NEYMON_OBF: "..tostring({v_err})) end',
        f"return {v_fn}()",
        "end",
    ]
    obf_code = "\n".join(obf_lines) + "\n"

    # Round-trip decode verification in Python using the exact Luau arithmetic
    reassembled = "".join(shuffled_chunks[i - 1] for i in lua_order)
    assert reassembled == b64, "Chunk reassembly mismatch!"
    inv_map = {ord(ch): idx for idx, ch in enumerate(alphabet)}
    acc = bits = pos = 0
    klen = len(key)
    decoded_bytes = bytearray()
    for ch in reassembled:
        c = ord(ch)
        if c != 61 and c in inv_map:
            acc = acc * 64 + inv_map[c]
            bits += 6
            if bits >= 8:
                bits -= 8
                b = (acc // (2 ** bits)) % 256
                acc = acc % (2 ** bits)
                orig = (b - key[(pos % klen)] - ((pos * 13 + 7) % 256)) % 256
                pos += 1
                decoded_bytes.append(orig)
    assert bytes(decoded_bytes) == raw_bytes, "Round-trip decode mismatch!"

    check_luau_structure(obf_code, "ObfuscatedBuild")
    with open(OUT_PATH, "wb") as f:
        f.write(obf_code.encode("utf-8"))
    print(f"Wrote {OUT_PATH} ({len(obf_code)} bytes, round-trip verified 100%)")


if __name__ == "__main__":
    main()
