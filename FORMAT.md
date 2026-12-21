# GTA VI Save Format: Definitive Byte-Level Map

Status: integration of research tracks A to F plus coordinator notes, 2026-12-20.
Confidence labels used on every field: PROVEN (measured directly in the sample bytes or verified by an exact cross-file check), PROBABLE (fits all samples, not the only possible reading), OPEN (bytes recorded, meaning not established).
Evidence pointers name the track file in `research/` that established the field.
All integers are little-endian unless stated otherwise. Endianness is PROVEN for the whole format: sizes, the timestamp, and both string encodings decode sensibly only in LE (track-b-player.md).

Samples covered: four containers from one save set (Player, SARC0001, SARC0015, SettingsProfileSettings), each with blob 0, blob 1, and a manifest, plus one unrelated file treated in section 6.

Field count summary (counting method stated so the totals are auditable): PROVEN field entries total 282, made of 8 manifest fields, 7 blob 1 fields, 5 ASAV header fields distinct from the blob 1 set, 1 Settings JSON payload region, 260 Settings scalar leaves (proven as to offset, value, and type; their human meanings are OPEN), and 1 SARC-only constant at ASAV offset 0x170 (proven as a byte value; its role is PROBABLE). OPEN items total 23, registered in section 7.

## 1. Overview: the save set layout

### 1.1 Folder tree (PROVEN, track-a-manifest.md)

```
saves/
  0009000000000001/                                  title id folder (identity OPEN, see section 7)
    00000000-0000-0000-0000-00007952987a/            profile GUID folder (identity OPEN, see section 7)
      Player~333dc56ddffd8ea0/                       container folder
        v32/                                         version folder
          0                                          blob 0, "Save Game Data"
          1                                          blob 1, "Save Game Header", always 296 bytes
          manifest                                   container descriptor
      SARC0001~f3a9b5e1a0576e49/
        v1/  {0, 1, manifest}
      SARC0015~f3ad35e1a05a7da0/
        v7/  {0, 1, manifest}
      SettingsProfileSettings~0b4e25fca06268d0/
        v1/  {0, 1, manifest}
```

| Container | Version folder | Blob 0 size | Blob 1 size | Manifest size |
|---|---|---|---|---|
| Player | v32 | 2012 | 296 | 58 |
| SARC0001 | v1 | 598880 | 296 | 62 |
| SARC0015 | v7 | 591776 | 296 | 62 |
| SettingsProfileSettings | v1 | 7344 | 296 | 92 |

- Blob 0 is the payload ("Save Game Data") and blob 1 is the per-container metadata record ("Save Game Header"). PROVEN: the manifest names them in that order, and blob 1 offset 0x04 equals blob 0's size in all four containers (track-a-manifest.md, track-b-player.md).
- The version folder number exists only in the folder name. The manifest contains no version field. What increments it is OPEN (leading candidate: a per-container revision counter; Player at 32 versus 1 for two containers fits a frequently rewritten profile container). Evidence: track-a-manifest.md.
- Neither parent folder name appears inside any manifest, and neither feeds the folder suffix hash below. Both parent names are OPEN: leading candidate is platform-assigned user and title identifiers rendered as hex. The GUID-shaped folder has only its low 48 bits nonzero (`...00007952987a`), and `0009000000000001` is shaped like a 64-bit numeric identifier in hex. Assigning either a specific documented meaning (XUID, service configuration ID, sandbox ID, title ID) would be a guess. Evidence: track-a-manifest.md.
- Documented platform background, NOT sample proof: this layout resembles Microsoft's Xbox / GameCore connected-storage game-save model (named containers holding named blobs under per-user and per-title folders). See track-f-signing.md section 5.

### 1.2 Container folder suffix: FNV-1a 64 of the base name (PROVEN, track-a-manifest.md)

The suffix after `~` in each container folder name is the FNV-1a 64-bit hash of the container base name's ASCII bytes.

Algorithm:

```
h = 0xcbf29ce484222325
for each byte b of the base name (ASCII, original case, no NUL terminator, no length prefix):
    h = (h XOR b) * 0x100000001b3   (modulo 2^64)
suffix = h rendered as 16 lowercase hex digits, zero-padded
```

Worked examples, all four exact:

| Base name | Computed FNV-1a 64 | Folder suffix | Match |
|---|---|---|---|
| Player | 333dc56ddffd8ea0 | 333dc56ddffd8ea0 | exact |
| SARC0001 | f3a9b5e1a0576e49 | f3a9b5e1a0576e49 | exact |
| SARC0015 | f3ad35e1a05a7da0 | f3ad35e1a05a7da0 | exact |
| SettingsProfileSettings | 0b4e25fca06268d0 | 0b4e25fca06268d0 | exact |

Tested and rejected on all four names: FNV-1 64, FNV-1a over UTF-16LE (with and without NUL), FNV-1a over ASCII with trailing NUL, djb2, djb2-xor, sdbm, Jenkins one-at-a-time, CRC-64-ECMA, and the first 8 bytes of MD5, SHA-1, and SHA-256 of the name. The suffix is a function of the name only: it does not depend on the version folder, blob sizes, or blob bytes. An editor never regenerates or renames container folders (track-f-signing.md verdict).

## 2. Manifest format (PROVEN, track-a-manifest.md)

The manifest has no magic, no header, no version field, no blob count, no sizes, no hashes, and no timestamps. It is exactly four length-prefixed ASCII strings back to back and nothing else: a u32 LE byte length followed by that many ASCII bytes (no NUL), repeated four times, consuming the file exactly with zero trailing bytes in all four samples.

| # | Field | Type | Value in all samples | Confidence | Evidence |
|---|---|---|---|---|---|
| 1 | String 1 length | u32 LE | 6 / 8 / 8 / 23, equals the byte length of string 1 | PROVEN | track-a-manifest.md |
| 2 | String 1 | ASCII, no NUL | Container base name: `Player`, `SARC0001`, `SARC0015`, `SettingsProfileSettings` | PROVEN | Equals the folder base name before `~` in all 4 cases |
| 3 | String 2 length | u32 LE | Same as field 1 | PROVEN | track-a-manifest.md |
| 4 | String 2 | ASCII, no NUL | Byte-identical repeat of string 1 | PROVEN (value); OPEN (why duplicated) | track-a-manifest.md |
| 5 | String 3 length | u32 LE | 14 | PROVEN | track-a-manifest.md |
| 6 | String 3 | ASCII, no NUL | `Save Game Data` | PROVEN | Constant in all 4 containers; labels blob 0 |
| 7 | String 4 length | u32 LE | 16 | PROVEN | track-a-manifest.md |
| 8 | String 4 | ASCII, no NUL | `Save Game Header` | PROVEN | Constant in all 4 containers; labels blob 1; file ends immediately after |

Exact byte accounting per container. Size formula: `2 * (4 + len(name)) + (4 + 14) + (4 + 16)`.

| Container | Name length | Accounting | Total | Actual file size |
|---|---|---|---|---|
| Player | 6 | 2x10 + 18 + 20 | 58 | 58 |
| SARC0001 | 8 | 2x12 + 18 + 20 | 62 | 62 |
| SARC0015 | 8 | 2x12 + 18 + 20 | 62 | 62 |
| SettingsProfileSettings | 23 | 2x27 + 18 + 20 | 92 | 92 |

The manifest size is fully explained by the four strings; there is no room for any hidden field. A byte-level search found no MD5, SHA-1, SHA-256, CRC32, or blob-size sequence (either endianness) from blobs 0 or 1 anywhere in any manifest (track-a-manifest.md, track-f-signing.md).

Interpretation of the four strings: PROBABLE. Leading candidate: two parallel arrays of two entries, one entry per blob. Array 1 (strings 1 and 2) holds each blob's name, and both blobs carry the container's base name. Array 2 (strings 3 and 4) holds each blob's type label: blob 0 is "Save Game Data", blob 1 is "Save Game Header". The alternative reading, two sequential pairs, cannot be excluded from these samples. Only the flat sequence of four strings is PROVEN.

Note: the user-facing save slot titles are NOT in the manifest. They live in blob 1 offset 0x24 and blob 0 offset 0x28 (sections 3 and 4). The manifest labels are fixed type labels, not titles.

Editor policy: keep the manifest byte-identical unless the container base name changes. There is no checksum or signature in it to recompute (track-f-signing.md).

## 3. Blob 1, "Save Game Header" (296 bytes, all containers)

Blob 1 is a fixed 296-byte per-container metadata record that mirrors selected blob 0 header fields. It contains no container payload data: a byte-by-byte diff of all four blob 1 files against Player shows every differing byte falls inside the size, identifier, timestamp, SARC-copy, and title fields, and everything from the end of the title to byte 296 is zero and identical (track-b-player.md, track-d-settings.md, track-f-signing.md). Blob 1 entropy is 0.71 to 1.53 bits per byte overall and exactly 0 from offset 64 to the end, so no 32-byte or 64-byte signature can be hiding in it (track-f-signing.md).

| Offset | Size | Type | Meaning | Values (Player / SARC0001 / SARC0015 / Settings) | Confidence | Evidence |
|---|---|---|---|---|---|---|
| 0x00 | 4 | u32 LE | Constant 6 in all four containers. Leading candidate: header format version or fixed field count | 6 / 6 / 6 / 6 | PROVEN (value); OPEN (meaning) | track-b-player.md, track-f-signing.md |
| 0x04 | 4 | u32 LE | Total size of blob 0 | 2012 / 598880 / 591776 / 7344 | PROVEN | Equals each container's real blob 0 file size in all 4 cases |
| 0x08 | 8 | bytes | UNIDENTIFIED per-container field. Player `08 7b ec d5 c5 17 e4 f8`, SARC0001 `a6 f0 a9 31 c0 29 2e 17`, SARC0015 `ce 97 e7 26 00 12 99 cd`, Settings `13 c2 b9 bf 65 50 51 c5` | Different in all 4 containers | OPEN | track-b-player.md, track-f-signing.md, coordinator-notes.md |
| 0x10 | 8 | u64 LE | Unix timestamp in seconds, byte-identical copy of blob 0 offset 0x20 (high word zero) | 1795640583 (2026-11-25 21:03:03 UTC) / 1795376922 (2026-11-22 19:48:42 UTC) / 1795641300 (2026-11-25 21:15:00 UTC) / 1795548352 (2026-11-24 19:25:52 UTC) | PROVEN (copy relationship and value) | track-b-player.md, track-d-settings.md, track-f-signing.md |
| 0x18 | 4 | bytes | Low half of the 8-byte field at 0x18: zero for Player and Settings; `00 44 64 8d` for both SARC containers, byte-identical to blob 0 header bytes 0x154 to 0x157 in both SARC containers | 0 / 0x8d644400 as stored / 0x8d644400 as stored / 0 | OPEN (deliberate copy versus shared-field coincidence cannot be separated) | track-b-player.md, track-f-signing.md |
| 0x1C | 4 | u32 LE | Copy of blob 0 offset 0x18 | 0 / 598845 / 591739 / 0 | PROVEN (as a copy) | track-b-player.md, track-f-signing.md |
| 0x20 | 4 | u32 LE | Copy of blob 0 offset 0x1C (logical or unpacked size, see section 4) | 2012 / 1880032 / 1869392 / 7344 | PROVEN (as a copy) | track-b-player.md, track-d-settings.md |
| 0x24 | 260 | UTF-16LE string slot | Display title, NUL padded to the end of file: `Player`, `Company Cars`, `(Auto) Voitures de fonction`, `Profile Settings`. Slot runs to the fixed file end at 0x128, giving 130 UTF-16 code units | Matches each container's blob 0 title at 0x28 | PROVEN | track-b-player.md, track-d-settings.md |
| Title end to 0x128 | varies | zero fill | Padding after the title. Last nonzero byte: 0x2E Player, 0x3A SARC0001, 0x58 SARC0015, 0x42 Settings | All zero in all 4 files | PROVEN | track-b-player.md |

### 3.1 The unidentified 8-byte field at +0x08, and editor policy

This field matches no tested construction (full list in section 5): no full or truncated MD5, SHA-1, SHA-256, SHA-512, SHA3-256, BLAKE2s, BLAKE2b, CRC32, CRC32C, Adler-32, FNV-1 or FNV-1a 32/64, Jenkins one-at-a-time, CRC-64-ECMA, or xxHash (xxh32, xxh64, xxh3_64) of blob 0, of any tested slice of blob 0, of blob 1, of the manifest, or of the container name, in either byte order or hex-ASCII form. Its bytes do not occur anywhere inside the corresponding blob 0, and it does not match the container folder suffix. Leading candidates, in order: (1) a per-save random or platform-assigned identifier, (2) a hash under an untested construction (keyed, seeded, salted, or over the decompressed payload), (3) two unrelated u32 fields stored together. Evidence: track-b-player.md, track-f-signing.md, coordinator-notes.md addendum.

Editor policy, mandatory: preserve blob 1 +0x08 byte-exact on every export. Never zero it, never randomize it, never attempt to recompute it.

## 4. Blob 0, the "ASAV" container

Blob 0 opens with a fixed header, 368 bytes (0x170) for plain containers and 384 bytes (0x180) for the SARC containers, followed by the payload. The header table below is shared by all four containers; per-container payload sections follow.

### 4.1 ASAV header field table (offsets 0x00 to 0x16F, plus the SARC extension)

| Offset | Size | Type | Meaning | Values (Player / SARC0001 / SARC0015 / Settings) | Confidence | Evidence |
|---|---|---|---|---|---|---|
| 0x00 | 4 | ASCII | Magic `ASAV` (41 53 41 56) | Same in all 4 | PROVEN | track-b-player.md, track-c-sarc.md, track-d-settings.md |
| 0x04 | 4 | u32 LE | Per-container field. Leading candidate: format or object version | 2 / 1 / 2 / 2 | OPEN | track-b-player.md, track-c-sarc.md. Does not match the folder versions (v32, v1, v7, v1) |
| 0x08 | 4 | u32 LE | Per-container field. Leading candidates: object or record count, or content type id | 3 / 1 / 1 / 2 | OPEN | track-b-player.md, track-c-sarc.md. No correlating field found (Player payload count is 11, not 3) |
| 0x0C | 4 | u32 LE | Transform flags: 1 for the two plain containers (Player, Settings), 3 for the two transformed SARC containers | 1 / 3 / 3 / 1 | PROBABLE | Value 1 exactly where payloads are plain and readable, 3 exactly where payloads are high-entropy and about 3.2x smaller than the 0x1C size field. Which bits mean what is OPEN. track-b-player.md, track-c-sarc.md, track-d-settings.md |
| 0x10 | 4 | u32 LE | Extra header size for flag 3 containers: 384 (0x180). Zero for flag 1 containers, whose payload offset is the base header size at 0x14 | 0 / 384 / 384 / 0 | PROBABLE | 384 = 368 + 16; both SARC payloads share an identical first 76 bytes from 0x170, consistent with a 16-byte extra block at 0x170 to 0x17F before the real payload at 0x180. track-b-player.md, track-c-sarc.md |
| 0x14 | 4 | u32 LE | Base header size, 368 (0x170) | 368 in all 4 | PROVEN | For both flag 1 containers the payload demonstrably starts at 0x170 (Player record; Settings JSON opening brace). track-b-player.md, track-d-settings.md |
| 0x18 | 4 | u32 LE | Size-like field A. Zero for flag 1 containers; nonzero only for flag 3. See section 4.4 for the full size discussion | 0 / 598845 / 591739 / 0 | OPEN | track-b-player.md, track-c-sarc.md. Copied into blob 1 at 0x1C (PROVEN as a copy, section 3) |
| 0x1C | 4 | u32 LE | Logical or unpacked size. Equals the file size for both plain containers; about 3.14x and 3.16x the file size for the SARC containers, a plausible decompression ratio | 2012 / 1880032 / 1869392 / 7344 | PROBABLE | track-b-player.md, track-c-sarc.md, track-d-settings.md. Copied verbatim into blob 1 offset 0x20 in all 4 containers (PROVEN as a copy) |
| 0x20 | 4 | u32 LE | Unix timestamp, seconds (low word of a u64; see 0x24) | 1795640583 / 1795376922 / 1795641300 / 1795548352, decoding to 2026-11-22 to 2026-11-25 UTC | PROVEN | Decodes to plausible save dates in LE only; same value at blob 1 offset 0x10 in all 4 containers. track-b-player.md, track-c-sarc.md, track-f-signing.md |
| 0x24 | 4 | u32 LE | Zero high half of the timestamp (the field behaves as a u64 with value under 2^32) | 0 in all 4 | PROBABLE | Zero in all 4 containers in both blob 0 (0x24) and blob 1 (0x14). track-b-player.md |
| 0x28 | 256 | UTF-16LE string slot | Display title, NUL padded: `Player`, `Company Cars`, `(Auto) Voitures de fonction`, `Profile Settings` | Same strings as blob 1 offset 0x24 | PROVEN | Slot boundary at 0x128 proven by the ASCII name starting exactly there in all 4 containers. track-b-player.md, track-c-sarc.md, track-d-settings.md |
| 0x128 | 40 | ASCII string slot | Internal container name, NUL padded: `Player`, `SARC0001`, `SARC0015`, `SettingsProfileSettings` | Matches the folder base name and manifest strings 1 and 2 | PROBABLE (40-byte width inferred) | Width inferred because SARC-only nonzero metadata begins at 0x150 in both SARC headers and this slot is zero in Player and Settings from the end of the name to 0x150. track-b-player.md, track-c-sarc.md |
| 0x150 | 16 | bytes | SARC-only metadata region. Zero in Player and Settings. In both SARC containers, bytes 0x155 to 0x15B are `44 64 8d 7b 94 8c 42` (an 11-byte shared sequence runs from 0x155 when the blob 1 copy at section 3 is included), and the u32 at 0x15C is 1 for SARC0001 and 15 for SARC0015; SARC0015 also has byte 0x152 = 0x01 | See values | OPEN | Leading candidate for 0x15C: the numeric SARC index, since it matches the container names exactly. The shared bytes are a PROBABLE SARC type identifier; exact field boundaries are OPEN. track-b-player.md, track-c-sarc.md |
| 0x160 | 4 | u32 LE | Unidentified hash-like value (stored with a zero u32 at 0x164, so it also reads as a u64 with zero high half). Player 0x4A8BFA4E, SARC0001 0xE003D623, SARC0015 0xE1DF8264, Settings 0x5BD78792 | Different in all 4 | OPEN | No match against any tested construction; full list in section 5. Editor policy: preserve byte-exact. track-b-player.md, track-c-sarc.md, track-d-settings.md, track-f-signing.md, coordinator-notes.md |
| 0x164 | 4 | u32 LE | Zero padding inside the header trailer | 0 in all 4 | PROBABLE | track-b-player.md |
| 0x168 | 8 | u64 LE | Total blob 0 file size | 2012 / 598880 / 591776 / 7344 | PROVEN | Equals the real file size in all 4 containers. track-b-player.md, track-c-sarc.md, track-d-settings.md |

### 4.2 Player payload (binary record, offsets 0x170 to 0x1D7, then zero fill)

Player blob 0 is 2012 bytes. Only 68 of its bytes are nonzero. The payload is one small record at 0x170; everything from 0x1D8 to end of file (1540 bytes) is zero fill, PROBABLE unused capacity (track-b-player.md).

| Offset | Size | Type | Meaning | Value | Confidence | Evidence |
|---|---|---|---|---|---|---|
| 0x170 | 4 | u32 LE | Payload record entry count | 11 | PROBABLE | Exactly eleven 8-byte pairs follow the 12-byte record header before the sentinel region |
| 0x174 | 4 | u32 LE | Record type or version | 3 | OPEN | Single sample; no second Player-class payload to compare |
| 0x178 | 4 | u32 LE | Hash-like record key | 0x8107DB99 | OPEN | Leading candidate: hashed field or class name, in the style of the Settings JSON `$0x........` keys. The key itself is not identified |
| 0x17C | 4 | u32 LE | Value attached to the record key at 0x178 | 190 (0xBE) | OPEN | Candidates: byte length, count, or the keyed field's value; inseparable with one sample |
| 0x180 | 88 | 11 x (u32, u32) | Integer pair table, terminated by a pair whose first word is 0xFFFFFFFF at 0x1D0 | See pair table below | Structure PROBABLE, meaning OPEN | track-b-player.md |
| 0x1D8 | 1540 | bytes | Zero fill to end of file (0x7DC) | All zero, verified byte by byte | PROBABLE | track-b-player.md |

Pair table (offset 0x180):

| # | Offset | First u32 | Second u32 | Note |
|---|---|---|---|---|
| 0 | 0x180 | 28 | 200 | |
| 1 | 0x188 | 3072 (0xC00) | 191 | 3072 is a round binary value; candidate flag mask or byte size |
| 2 | 0x190 | 28 | 230 | First word repeats pair 0, so the first word is not a unique key |
| 3 | 0x198 | 32 | 1200 | 1200 is a round value; candidate money, price, or limit |
| 4 | 0x1A0 | 1 | 1120 | Second words 1120 to 1124 run consecutively in pairs 4 to 8 |
| 5 | 0x1A8 | 11 | 1121 | |
| 6 | 0x1B0 | 3231 (0xC9F) | 1122 | Largest non-round value in the table; leading gameplay candidate in this blob (money or a score-like counter), unproven |
| 7 | 0x1B8 | 0 | 1123 | |
| 8 | 0x1C0 | 0 | 1124 | |
| 9 | 0x1C8 | 0 | 170 | |
| 10 | 0x1D0 | 4294967295 (0xFFFFFFFF) | 0 | Reads as an end or null sentinel rather than data |

Interpretation limits, stated plainly (track-b-player.md):

- First words repeat (28 twice, 0 three times), so they cannot be unique keys. Second words contain a clean consecutive run (1120 to 1124). Leading structural candidate: (value, id) pairs, with ids 200, 191, 230, 1200, 1120 to 1124, 170, and a sentinel. The reverse reading (id, value) cannot be ruled out. OPEN.
- Money: no proven field. The only plausible money-sized candidates in the whole blob are 3231, 1200, and 3072, all inside this pair table. OPEN.
- Playtime: no proven field. No value looks like accumulated seconds; the only seconds-shaped value is the save timestamp itself. OPEN.
- Progress or percentage: no proven field. OPEN.
- Floats: none. Reading every aligned u32 in the header and payload as f32 gives only denormal-scale values; there is no plausible f32 or f64 anywhere in blob 0 outside the string slots. PROVEN for the aligned scan performed (track-b-player.md).

### 4.3 SettingsProfileSettings payload (JSON document, offsets 0x170 to EOF)

Settings blob 0 is 7344 bytes: the 368-byte ASAV header (section 4.1, flag at 0x0C = 1, plain), then a 6976-byte plaintext JSON document starting with `{` at 0x170 and ending with `}` at 0x1CAF, exactly at end of file. No trailer, no padding. PROVEN: the payload parses as valid JSON with a standard parser, consuming the payload to its final byte (track-d-settings.md).

Document shape (all PROVEN from the parse and the raw text, track-d-settings.md):

- One root object with a single key, `$0x8c1c3948` at file offset 0x0174, holding 7 entries: two sentinel scalars plus 5 nested group objects.
- 29 objects in total, 288 keys in total, 260 scalar leaves: 168 ints, 83 bools, 8 floats, 1 string.
- No arrays anywhere: every value is a scalar or an object. PROVEN.
- Formatting: CRLF line endings, one tab of indentation per depth level. Floats appear in two spellings: short form at shallow depth in `$v` fields (`2.0`, `5.0`) and six-decimal form inside the `$0x17d82a47` group (`1.000000`, `10.000000`, `7.000000`). An editor that rewrites the document with the same tab and CRLF formatting keeps every recorded offset valid.
- The full leaf table (all 260 leaves with file offset, hash key, parent path, value, and type) and the full JSON text are in track-d-settings.md sections 4 and Appendix A. They are not duplicated here; this section records the structural facts an editor implements against.

Key system:

- Every key except the structural markers `$v`, `$x`, `$y`, and `$data` is an opaque 32-bit hash written as `$0x........`. No human-readable setting names, language codes, or string values exist anywhere in the file. PROVEN by full-text scan of the parsed document (track-d-settings.md).
- Keys are scoped per parent object, not globally unique: 223 distinct keys cover 288 key slots, and whole subgroups repeat under different parents (`$0x8f12d59c`, `$0xe76cda01`, `$0xcb20b040` each appear twice, with different contents in at least the `$0x8f12d59c` case). PROVEN. A dictionary must therefore be keyed by full parent path, not by bare hash.
- The single string leaf in the whole document is `$data: "0xaa176149"` at file offset 0x1BB0, inside `$0x4b62d3b2`, a hex-formatted 32-bit value, not text. Its meaning is OPEN.

Structural markers:

| Marker | Where | Values | Reading | Confidence | Evidence |
|---|---|---|---|---|---|
| `$0x1141d443` | First entry of 26 of 29 objects | Always 6 | Sentinel key, PROBABLE per-object type metadata, not a user setting | PROBABLE | 26 of 26 occurrences are 6. track-d-settings.md |
| `$0x112b5803` | Second entry of the same 26 objects | 0 in 24 objects, 2 in `$0xb80c6ae8`, 5 in `$0x23683a0d` | Sentinel key, PROBABLE per-object sub-type or count | PROBABLE | track-d-settings.md |
| `$v` | 2 objects only: `$0xb80c6ae8`, `$0x23683a0d` | 2.0 and 5.0 | PROBABLE schema version marker for its object | PROBABLE | Exact correlation, PROVEN at byte level: `$0x23683a0d` has `$v: 5.0` and `$0x112b5803: 5`; `$0xb80c6ae8` has `$v: 2.0` and `$0x112b5803: 2`. Meaning stays PROBABLE |
| `$x` / `$y` | Object `$0xf11f9fe5` inside `$0x17d82a47` | 1.0 / 1.0 | Vector-like pair; the object carries no sentinel keys | PROVEN (values and placement); OPEN (meaning) | track-d-settings.md |
| `$data` | Object `$0x4b62d3b2` inside `$0x6b34fe60` | `"0xaa176149"` | Only string leaf; object carries no sentinel keys | PROVEN (value); OPEN (meaning) | track-d-settings.md |

Value-shape facts (track-d-settings.md):

- Floats in 0.0 to 1.0: none. No fractional float exists in the file. The 8 float leaves are 1.0 (x3, one of them the `$x`/`$y` pair counted once each in the leaf table), 2.0, 5.0, 7.0, and 10.0 (x2). A classic 0.0 to 1.0 sensitivity, volume, or brightness slider is therefore not present in float form. PROVEN.
- Ints: range 0 to 13. Excluding sentinels, values cluster on 0, 5, 7, and 10, which fits 0 to 10 step sliders stored as ints and small enums better than percentages. PROBABLE as a class reading; individual assignments OPEN.
- The single int above 10 is `$0x6a510681: 13`, inside `$0xe76cda01` (first occurrence). Track D records its position as 0x061E in its value-shape analysis and as 0x062A in its leaf table (track-d-settings.md sections 3.3 and 4); the two offsets differ in the source and are both carried here rather than silently reconciled. It could be an enum index; it is NOT labeled a language setting anywhere in this map, because no name evidence exists. OPEN.
- Bools: 83 leaves, 59 true and 24 false, with several all-true clusters, consistent with feature-toggle groups at defaults. PROBABLE as a class, OPEN per key.
- Values look like defaults overall. Any mapping from a hash key to a named setting is OPEN until a hash dictionary or a second, changed sample exists.

### 4.4 SARC0001 and SARC0015 payloads (transformed, decode BLOCKED)

Both SARC containers share the section 4.1 header with flag 3 at 0x0C and 384 at 0x10. They are the same record format and the same save category, two saves written three days apart: SARC0001 is titled "Company Cars" (2026-11-22 19:48:42 UTC, folder v1, header field 0x04 = 1) and SARC0015 is titled "(Auto) Voitures de fonction" (2026-11-25 21:15:00 UTC, folder v7, header field 0x04 = 2), the same category name in French with an autosave prefix. PROVEN at the container level; the meaning of the 0x04 difference is OPEN (track-c-sarc.md).

SARC-only header extension:

| Offset | Size | Type | Meaning | Values | Confidence | Evidence |
|---|---|---|---|---|---|---|
| 0x170 | 16 | bytes | SARC-only constant `7bae148225e58d9d4b3eb1b2d2f50cad`, byte-identical in both SARC files, absent from the plain files (whose payloads start at 0x170) | Same in both | PROVEN (byte value); PROBABLE (role: SARC-specific constant, type GUID, fixed key id, or fixed nonce material); OPEN (exact role) | It is not a per-file IV, because it does not vary per file. track-c-sarc.md, track-b-player.md |
| 0x180 | rest of file | bytes | Transformed payload: 598496 bytes (SARC0001), 591392 bytes (SARC0015). Both payload lengths and both total file sizes are multiples of 16 | See sizes | PROVEN (arithmetic) | track-c-sarc.md |

Size fields for flag 3 containers (full discussion in track-c-sarc.md):

- PROVEN facts: SARC0001 field A (0x18) = 598845, total file size 598880 (difference 35), payload from 384 = 598496 (field A is 349 larger), field B (0x1C) = 1880032, divisible by 16. SARC0015 field A = 591739, total 591776 (difference 37), payload 591392 (field A is 347 larger), field B = 1869392, divisible by 16. Ratios field B / field A: 3.139 and 3.159.
- PROBABLE reading: the pair is (transformed size, original size) for the payload, so the SARC plaintext is about 1.88 MB, reduced about 3.15 to 1 before or during transformation, consistent with compression of structured save data.
- OPEN problem: field A equals no stored length in the file, and the deltas (349 and 347 against the payload, 35 and 37 against the total) are not constant between files, so field A is not a simple stored byte count plus fixed overhead. It may count a compressed stream measured before final block padding with a per-file trailer, or a size in a different unit or of a different sub-structure. Two samples cannot settle this.

Payload measurements (all PROVEN, track-c-sarc.md):

- Entropy: mean 4 KB block entropy 7.95 bits in both files; every block after the header block sits between 7.9 and 7.97 bits. Payload zero-byte fraction 0.45 and 0.44 percent (uniform random: 0.39 percent). Longest zero run in either payload: 2 bytes. No padding regions, no sparse areas, no low-entropy sections anywhere.
- No readable strings: ASCII runs of length 5 or more inside the payloads are all short random fragments; the only UTF-16LE string of 4 or more characters in either file is the header title, and the only meaningful ASCII string is the header name field. No item, weapon, vehicle, or mission names, no file paths, no URLs, no `$0x` style keys anywhere in either payload.
- No repeated blocks: neither payload contains a single repeated aligned 16-byte block or a single repeated aligned 8-byte block. No ECB-style block reuse.
- No trailer: the last 256 bytes of both files are uniformly random-looking, with no magic, zero padding, length field, or visible trailer structure. Whether the final bytes contain an authentication tag inside the transformed layer cannot be determined by inspection. OPEN.

Cross-file correlation, the central finding (PROVEN measurements, track-c-sarc.md):

- Aligned byte equality over the common length: 4.00 percent overall, 3.95 percent for the payload alone. Independent random data would give 0.39 percent, and the two payloads' own marginal distributions predict 0.391 percent if independent.
- The correlation exists only at lag zero: at every tested nonzero lag (plus and minus 1, 2, 4, 8, 16, 100, 4096 bytes) equality falls back to 0.38 to 0.40 percent.
- Byte value correlation 0.522. Mean absolute difference 49.62 (independent uniform data: 85.3). Absolute difference at most 16 in 35.26 percent of positions. The (A minus B) mod 256 distribution peaks symmetrically at 0 (3.95 percent), minus 1 (2.03), plus 1 (2.02), minus 2 (1.66), plus 2 (1.62). XOR below 16 in 24.38 percent of positions (chance 6.25 percent).
- Identical regions: the payload is byte-identical from 0x180 for 60 bytes (first difference at 0x1BC), and one island of about 950 bytes at file offsets roughly 0x2450 to 0x27F5 is byte-identical between the two saves (256-byte windows at 0x2480, 0x2580, 0x2680 are 99.6, 99.2, and 99.6 percent equal). Exactly 56 aligned 16-byte blocks are identical between the two files, every one at the same offset in both, none at a shifted offset.
- Interpretation, PROBABLE: both payloads were produced by the same byte-wise, position-dependent transform using an identical pad or keystream in both files, over plaintexts that are byte-wise close. This single model explains every measurement: uniform marginals (the pad is uniform), positional correlation (the pad is shared), small signed differences and small XORs (the plaintexts are close under both readings), identical islands (unchanged plaintext under a shared pad gives unchanged ciphertext), and no repeated blocks (a position-dependent pad never repeats a block mapping).
- PROVEN exclusions: the transform is not a block cipher mode with a per-file IV or chaining that propagates differences, not ECB, and not a short-period repeating XOR key.
- OPEN: whether the pad combines by addition or XOR (pair statistics cannot separate them; the symmetric signed-difference peak slightly favors addition, which is not proof), and how the pad is generated (fixed pad stored elsewhere, keystream from a fixed key and a fixed or header-derived nonce, or a seeded generator). The pad agreement extends over the full 591 KB at lag zero with no decay, so the agreement is full-length, not a prefix.

Compression evidence:

- Signature scan over both full files: zlib headers `78 9c`, `78 01`, `78 da` and gzip `1f 8b` appear only at chance counts for random data. LZ4 frame, zstd, bzip2, xz, and 7z magics: zero hits. The ASCII string "Oodle": zero hits.
- Decompression attempts: zlib, raw deflate (wbits -15), and gzip framing (wbits 31), plus lzma and bz2, each tried at offsets 0, 368, and 384 in both files: all 30 attempts failed. Every embedded `78 xx` candidate start (31 in SARC0001, 27 in SARC0015) was also tried as a zlib stream start: 0 succeeded.
- Conclusion: no standard compression stream is recoverable from either blob at any tested offset. Combined with the size ratio of about 3.15, the PROBABLE pipeline is compression first, then the byte-wise transform, so the compressed bytes are not visible until the transform is reversed. The compression algorithm itself is OPEN.

Decode status: BLOCKED. The exact missing proof is a recovered pad or keystream (or its generation rule) plus the compression layer underneath it; neither is derivable from these two samples alone. The concrete attack surface the correlation gives: wherever the two plaintexts are equal, the two ciphertexts are equal; wherever one plaintext can be guessed (for example a JSON opening or field-name hashes shared with the Settings file), the pad byte at that position is exposed for both files; the 950-byte identical island and the 60-byte identical start are confirmed equal-plaintext regions. A third SARC save, or a SARC save whose plaintext can be influenced, would strengthen the attack considerably (track-c-sarc.md).

Until decode is proven, an editor exports SARC containers byte-identical and refuses any write inside a flag 3 payload.

## 5. The signing question: full verdict

Verdict: no signature, HMAC, or standard hash of any blob exists in these samples. On the evidence, there is no game-side signature to forge and no stored standard checksum to recompute. A correct write is a consistency exercise (sections 5.2 and 5.3), and one field, blob 1 +0x08, remains the single place a content check could still be hiding (section 5.4). Evidence: track-f-signing.md, coordinator-notes.md.

### 5.1 What was tested, and the result

Every test below returned zero matches, in every container, excluding self-matches:

- Algorithms: MD5, SHA-1, SHA-256, SHA-512, SHA3-256, BLAKE2s, BLAKE2b, CRC32, CRC32C (Castagnoli, table-driven), Adler-32, FNV-1 and FNV-1a (32 and 64), Jenkins one-at-a-time, CRC-64-ECMA, and xxHash (xxh32, xxh64, xxh3_64; the xxHash pass is the coordinator addendum in coordinator-notes.md, which closed the one gap track F recorded).
- Forms searched: raw digest bytes, byte-reversed digests, lowercase hex as ASCII, uppercase hex as ASCII, and truncated digests (first 4, first 8, and first 16 bytes, raw and reversed).
- Sources hashed: every other file in the same container, every file in every other container, the container name string in seven forms (full name ASCII, UTF-16LE, UTF-16BE, full path with version folder as ASCII, prefix before the tilde as ASCII, hex suffix as ASCII, hex suffix decoded to raw bytes), slices of blob 0 (full file, full file with the 0x160 field zeroed, header 0x00 to 0x160, first 368, 352, 256, and 128 bytes, payload from 0x170 to end, payload from 356 on, nonzero payload 0x170 to 0x1D8), the manifest, payload plus container name, and the second sample file `Savegame_0_76wu.dat` in both directions.
- Targets searched: blob 1 (in particular offset 0x08 to 0x10), the manifest, blob 0 header and trailer fields (offsets 0x150 to 0x160, in particular the u32 at 0x160), and every sibling file.
- Structural exclusions, PROVEN by entropy and layout: blob 1 has no 32-byte or 64-byte high-entropy region (207 of its 296 bytes are zero in every copy), so no HMAC-SHA256, raw SHA-256 digest, Ed25519 signature (64 bytes), or RSA signature (128 to 512 bytes) is stored in it. The manifests end exactly after the string "Save Game Header" and have no tail at all. The folder suffix bytes (raw or ASCII hex) appear in no file of their container.
- A file named `save-signing.txt`, reported as gating a launcher's Saves Editor, is not present in these samples and is not corroborated by anything in them. Leading candidate, labeled inference in track-f-signing.md: a launcher-side control file, not a cryptographic signature inside the save files. OPEN until someone reads the actual file.

Platform framing (documented platform knowledge, NOT sample proof, track-f-signing.md section 5): in the Microsoft connected-storage model this layout resembles, integrity of saves at rest and in sync is a platform responsibility; the title is not given a per-blob signing key and no documented API has a title supply or verify an Ed25519, RSA, or HMAC signature over a save blob. Cloud sync validation is service-level metadata, not a field a local writer must reproduce. If any signing exists for this format, the samples point to it being platform-side rather than a game-side signature stored in the blobs. A PC port reading these files directly must be doing one of: no integrity check, storage emulation that ignores platform checks, or a game-side check inside blob 0's own ASAV format (nothing in blob 1 or the manifests performs that role).

### 5.2 What an editor MUST update on write

Finalize blob 0 first, then rebuild blob 1 from it. All of these are recomputable from proven copy relationships:

| # | Update | Rule | Evidence |
|---|---|---|---|
| 1 | Blob 0 offset 0x168 (u64 total size) | Set to the new total blob 0 size if the payload size changed | PROVEN equality in all 4 samples, track-f-signing.md |
| 2 | Blob 0 offset 0x1C and blob 1 offset 0x20 | Keep the proven copy relationship: blob 1 +0x20 copies blob 0 +0x1C. For plain containers +0x1C equals the file size; if a plain payload changes size, update both | track-b-player.md, track-d-settings.md, track-f-signing.md |
| 3 | Blob 1 offset 0x04 (u32 blob 0 size) | Set to the new total blob 0 size | PROVEN, track-f-signing.md |
| 4 | Blob 1 offsets 0x10, 0x1C, 0x20 | Copy from blob 0 offsets 0x20, 0x18, and 0x1C respectively, after blob 0 is final. If the write does not change those blob 0 fields, blob 1 keeps its existing values | PROVEN byte-for-byte copies in all 4 containers, track-f-signing.md. Blob 1 offset 0x18 low half is OPEN (section 3); preserve it as found |
| 5 | Timestamp, only if refreshed | If the editor stamps a fresh save time, write the same Unix seconds value to blob 0 offset 0x20 and blob 1 offset 0x10. The samples prove the copy relationship, not whether the reader checks freshness | track-f-signing.md |
| 6 | Display title, only if renamed | Write the same UTF-16LE, NUL padded string to blob 0 offset 0x28 (256-byte slot) and blob 1 offset 0x24 (260-byte slot) | PROVEN, track-f-signing.md |
| 7 | Blob 1 framing | Keep offset 0x00 as the literal u32 value 6, offsets 0x14 to 0x17 (within the timestamp copy's high word) and the field at blob 1 0x18 for plain containers as found, and the total size at exactly 296 bytes with zero padding after the title | track-b-player.md, track-f-signing.md |

### 5.3 What an editor MUST preserve

| Item | Policy | Evidence |
|---|---|---|
| Manifest files | Byte-identical, unless the container base name changes (it should not). No checksum or signature exists in them to recompute | track-a-manifest.md, track-f-signing.md |
| Container folder names, including the FNV-1a suffix | Never regenerate or rename. The suffix is part of the container identity the platform layer assigned | track-f-signing.md |
| Version folders | Never renumber | track-a-manifest.md (semantics OPEN) |
| Blob 1 offset 0x08 (8 bytes) | Preserve byte-exact. Never zero, never randomize, never recompute | track-f-signing.md, coordinator-notes.md |
| Blob 0 offset 0x160 (u32) and the whole ASAV trailer region around it (0x150 to 0x167) | Preserve as found, unless a future track decodes the field | track-f-signing.md |
| Blob 0 offset 0x18 and offset 0x1C for SARC containers | Preserve for same-size handling; an editor that changes a SARC payload size must first learn these fields' rules from the archive work. Today SARC payloads are not written at all (section 4.4) | track-f-signing.md, track-c-sarc.md |
| Signatures and hashes over the blobs | None to reproduce: no standard digest of any file, name, or slice is stored in any sibling file | track-f-signing.md |

### 5.4 The single decisive hardware experiment

Edit exactly one payload byte in blob 0 (for example one Settings JSON leaf value, or one Player pair word), update only the proven mirrored size and copy fields if the edit changes a size, and leave blob 1 offset 0x08 and blob 0 offset 0x160 completely untouched. Then load the save on the real target.

- If it loads: blob 1 +0x08 is an identifier, not a content check, and editors preserve it as-is permanently. The same result clears blob 0 +0x160 as a load gate for that container class.
- If it fails: one of those two fields is content-derived, the keyed or seeded construction candidates move up, and payload editing stays experimental until the construction is found.

Until that experiment runs, every payload write is experimental, however clean the format map is. This is the one experiment that still matters (track-f-signing.md).

## 6. Savegame_0_76wu.dat: unrelated negative control

`Savegame_0_76wu.dat` (1802529 bytes, SHA-256 `198382dc5b8146e04da0cb93988ec49ee50d2063776ff297a0353583c9cd032b`) is a Fallout: New Vegas save game in the Bethesda FOS format. It is not part of this format and must never be merged into this map. Evidence: track-e-dat.md.

- Header parses cleanly end to end with the documented pipe-delimited FOS layout: magic `FO3SAVEGAME` (11 bytes), header size 149, format version 0x30, language `ENGLISH`, 512x288 embedded screenshot (442368 bytes of raw RGB), character `Truth MerKs`, karma title `Drifter`, level 1, location `Goodsprings Home`, playtime `000.17.36`, plugin list `FalloutNV.esm`, `update.esp`, `update.esm`, `DeadMoney.esm`. The rest of the file is the FOS body (stats block, file location table, change forms, global data).
- It is the raw inner `savegame.dat` payload of the kind carried inside an Xbox 360 STFS container and reused by the Fallout: New Vegas Switch port (fnv-nx). The bytes alone cannot distinguish a 360 extraction from a Switch port write, because both carry this identical inner payload and there is no STFS wrapper in the file.
- Relationship to the save set: none. Byte searches found no extracted blob, container name, folder hash suffix, title folder, or GUID folder anywhere in it, at full-file, 1 KB, 256-byte chunk, or 64-byte granularity (the only 64-byte hits were all-zero tails matching a zero run, which is coincidence). It contains none of the manifest strings, zero occurrences of `ASAV`, and zero occurrences of UTF-16LE "Player". It is not an archive and not encrypted or compressed as a whole (overall entropy 4.37 bits per byte).
- Role in this project: negative control only. The size gap against the extracted set (1802529 bytes versus 1200012 for the four blob 0 files) needs no explanation, because the bundle premise is disproved.

## 7. OPEN items register

Every open field in one table. PROBABLE-but-unsettled items that block a capability are included and marked.

| # | Field or question | Location | Leading candidate | What proof would settle it |
|---|---|---|---|---|
| 1 | 8-byte per-container field | Blob 1 +0x08 | Per-save random or platform-assigned identifier; alternatively a keyed, seeded, or plaintext hash | The decisive experiment in section 5.4, or the game's own code |
| 2 | Hash-like u32 | Blob 0 +0x160 | Checksum or content hash with an unknown construction; alternatively a random identifier | Same decisive experiment, plus a second save of the same container where only the payload changes |
| 3 | Small u32 (values 2, 1, 2, 2) | Blob 0 +0x04 | Format or object version | A second save set, or game code, separating version from revision |
| 4 | Small u32 (values 3, 1, 1, 2) | Blob 0 +0x08 | Object or record count; alternatively content type id | A second save set with different container contents |
| 5 | Exact bit meanings of the transform flags | Blob 0 +0x0C (1 versus 3) | One bit or value selects the payload transform; compression choice may also live here | A third flag value in a new sample, or game code |
| 6 | Role of the extra header size field | Blob 0 +0x10 (0 versus 384) | Payload offset for transformed files | A flag 3 sample with a different extension size, or game code |
| 7 | Size-like field A (598845, 591739; zero for plain) | Blob 0 +0x18, copied to blob 1 +0x1C | A payload-related byte count for flag 3 containers only, possibly a compressed stream measured before final padding | A third SARC sample (three deltas would test constancy), or a decoded SARC payload |
| 8 | Logical size field for flag 3 (1880032, 1869392) | Blob 0 +0x1C, copied to blob 1 +0x20 | Decompressed payload size (PROBABLE) | A decoded SARC payload of exactly that length |
| 9 | SARC-only metadata group, including the shared 7 bytes `44 64 8d 7b 94 8c 42` and exact field boundaries | Blob 0 +0x150 to +0x15F | SARC type identifier, with the u32 at +0x15C as the numeric SARC index (1 and 15, PROBABLE) | A SARC container with a different index, or game code |
| 10 | Low half of the 8-byte field `00 44 64 8d` in SARC containers | Blob 1 +0x18 | Deliberate copy of blob 0 bytes 0x154 to 0x157, or a coincidence of a shared field | A SARC sample where the blob 0 source bytes differ from the blob 1 bytes, or game code |
| 11 | Meaning of the constant 6 | Blob 1 +0x00 | Header format version or fixed field count | A sample with a different value, or game code |
| 12 | Record type value 3 | Player payload +0x174 | Record type | A second Player-class payload with a different record |
| 13 | Record key 0x8107DB99 | Player payload +0x178 | Hashed field or class name, Settings style | A hash dictionary from the game binary, or a second Player record |
| 14 | Value 190 attached to the record key | Player payload +0x17C | Byte length, count, or the keyed field's value | A second Player record where the record size or content differs |
| 15 | Pair table semantics, including which field is money, playtime, or progress, if any | Player payload +0x180, eleven pairs | (value, id) pairs; money candidates 3231, 1200, 3072 | A second Player blob at a different gameplay state (one-value diff) |
| 16 | Human meaning of every Settings hash key (all 260 leaves), and of the sentinel pair `$0x1141d443` / `$0x112b5803` | Settings JSON, offsets 0x170 to EOF | Sentinel pair: per-object type and sub-type metadata (PROBABLE). Leaves: unnamed | A second Settings sample saved after changing exactly one in-game setting (one-key diff), or a hash dictionary from the game binary |
| 17 | Meaning of the only string leaf `"0xaa176149"` | Settings JSON, `$data` inside `$0x4b62d3b2` at 0x1BB0 | A stored 32-bit hash value in hex form | A second Settings sample, or game code |
| 18 | SARC payload transform: pad generation, combining operation (addition versus XOR), and the compression algorithm underneath | SARC payloads from 0x180 | Shared byte-wise position-dependent pad over compressed plaintext (PROBABLE model) | Known or guessed plaintext at a payload position (exposes pad bytes for both files), a third SARC save, or game code |
| 19 | What increments the version folder number | Folder names v32, v1, v7, v1 | Per-container revision or update counter | Observing the same container re-saved, or platform documentation proven against samples |
| 20 | Identity of the two parent folders | `0009000000000001` and `00000000-0000-0000-0000-00007952987a` | Platform-assigned title and user identifiers rendered as hex | Platform documentation proven against a second save set from a different user or title |
| 21 | Why the container name appears twice in the manifest | Manifest strings 1 and 2 | Two parallel per-blob name lists (PROBABLE) | A container whose two blobs carry different names, or platform documentation |
| 22 | `save-signing.txt` | Not in the samples | Launcher-side gate file with no cryptographic content (inference) | Reading the actual file, or observing the launcher's behavior around it |
| 23 | Platform-side validation beyond the extracted folders, and whether the reader checks timestamp freshness | Outside the samples | No such check: the extracted set is self-consistent without one | A successful or failed write-back test on the real target (section 5.4 covers the in-file half) |

## 8. Editable-today register

### 8.1 Editable NOW, with proof basis

| Field | How an editor writes it | Proof basis |
|---|---|---|
| Settings JSON scalar values, by hash key and full parent path (all 260 leaves: 168 int, 83 bool, 8 float, 1 string) | Parse the JSON at blob 0 offsets 0x170 to EOF, change a leaf's value keeping its JSON type, re-serialize with the original formatting (CRLF, tab indentation, original float spelling per depth) | Payload is plaintext JSON that parses to EOF with no trailer (PROVEN, track-d-settings.md). Types are read from the file itself. Caveat: the human meaning of every key is OPEN (register item 16), so the editor edits by hash key and path, never by invented name. Sentinel keys (register item 16) should be left alone by default |
| Settings size mirrors, when a JSON edit changes the file length | Update blob 0 +0x1C and +0x168, and blob 1 +0x04 and +0x20, per section 5.2 | PROVEN copy and equality relationships, track-d-settings.md, track-f-signing.md |
| ASAV display title (all containers) | Write the same UTF-16LE, NUL padded string to blob 0 +0x28 and blob 1 +0x24, within the smaller slot (130 code units) | PROVEN slots and cross-blob equality, track-b-player.md, track-f-signing.md |
| Player record integers as raw values | Rewrite any u32 word in the record header (except the count and sentinel, which are structural) or in the eleven pairs at 0x180, as a raw u32, same file size | Record layout PROBABLE to PROVEN as to positions and sizes, track-b-player.md. Caveat: pair semantics and every gameplay meaning are OPEN (register items 12 to 15), so the editor presents raw values with offsets, never labeled meanings |
| Blob 1 mirrored fields | Recompute or copy per section 5.2 items 1 to 7, after blob 0 is final | PROVEN copy relationships in all 4 containers, track-f-signing.md |
| Blob 1 +0x08, blob 0 +0x160, manifests, folder names, version folders | Not edited at all: carried over byte-exact by the export path | Preserve policy PROVEN as the only supported behavior, track-f-signing.md, coordinator-notes.md |

### 8.2 Gated fields, with blockers

| Gated capability | Blocker |
|---|---|
| Named settings (any Settings leaf presented under a human name such as volume, language, or sensitivity) | No hash key is mapped to a name. Blocked on register item 16: a one-key-diff second Settings sample or a hash dictionary from the game binary. Value-shape guessing is not accepted as proof (the lone int 13 is not a language setting) |
| Money editing (Player) | No Player field is proven to be money. Candidates 3231, 1200, and 3072 sit inside a pair table whose (value, id) versus (id, value) reading is itself unsettled. Blocked on register item 15: a second Player blob at a different gameplay state |
| Playtime and progress editing (Player) | No field is proven to hold either. Blocked on register item 15, same proof |
| Any SARC content read or write (vehicles, story state, world state in SARC0001 and SARC0015) | Payload decode is BLOCKED: the shared pad or keystream and the compression layer are both unrecovered. Blocked on register item 18. No SARC field of any kind is proven |
| SARC payload size changes and recompression | Blocked twice: decode first (item 18), then the field A rule (item 7) and the field B rule (item 8) must be proven before any size-changing write |
| Creating a container from scratch | Folder identity, version folder semantics, and blob 1 +0x08 generation are all unproven (register items 1, 19, 20). Cloning an existing container byte-exact and editing inside it is the only supported creation path |
| Any write presented as load-guaranteed | Blocked on the section 5.4 hardware experiment. Until it runs, all payload writes are experimental, because blob 1 +0x08 and blob 0 +0x160 cannot be recomputed and might, in principle, be validated by the reader |

## Addendum A: feature-architecture.md (present at integration time)

`research/feature-architecture.md` exists and was read for this addendum. It is an editor architecture spec, not a format source: it states that its format facts come from the coordinator notes and tracks A, B, D, E, and F, and it adds no new byte-level findings. Its relevant contributions to this map, all consistent with the sections above: the parser must carry a proof state (PROVEN, PROBABLE, OPEN) on every field and never upgrade one on its own; blob 1 +0x08 and blob 0 +0x160 are classed as preserve byte-exact, never recompute; flag 3 (SARC) containers are exported byte-identical until decompression and recompression are both proven; its export policy matches section 5.2 and 5.3 of this map (finalize blob 0, rebuild blob 1 from constants and copies, update only proven mirrored fields). Where its summary compresses a field's status (for example the Settings sentinel keys), this map's track-level labels govern.

## Addendum B: track-g-catalogs.md and track-h-sarc-attack.md (not present at integration time)

Neither file existed in `research/` when this map was finished. No content from them is included. When they land, the coordinator can append a short addendum here referencing them; any SARC decode claim from track H must be re-labeled against section 4.4, and any catalog or dictionary claim from track G against register item 16, before either changes a confidence label in this map.

## Addendum C: external resource leads (not present at integration time)

The resource reports `research/resource-awesome.md` (awesome-gta6-reverse-engineering index and the HolyRoses/gta6-explorer name-hash dictionaries, with dictionaries under `research/dicts/`) and `research/resource-xbox-names.md` (shrddr/xbox_names names.tsv for game_scarlett_master.exe, hunting named save, signing, checksum, and SARC routines) did not exist when this map was finished. Nothing from them is included, and no claim in this map depends on them. When either report lands, the coordinator can append a summary here. Standing rule for that addendum, set now: every claim sourced from those reports is labeled LEAD unless it is confirmed against the sample bytes in this map's sample set; a dictionary hit against a Settings hash key (register item 16) or a named routine relevant to the SARC transform (register item 18), blob 1 +0x08 (item 1), or blob 0 +0x160 (item 2) upgrades nothing by itself. Confirmation means the claim is tested against the actual bytes and the test is recorded.

---

# Addendum D (coordinator, 2026-12-20): post-delivery corrections and solved fields

This addendum supersedes the body where they conflict. Sources: the validation
harness (research/harness-report.md), the save-garage prior-art validation
(research/prior-art-save-garage.md), and the resource mining reports. Every
construction below was recomputed against all four sample containers.

## D1. Blob 1 +0x0C is SOLVED (was OPEN)
Chained Jenkins one-at-a-time over sign-extended bytes, seeded progressively
from 0, over six segments of the finished blob 1 in this order:
+0x10..0x18, +0x24..0x124, +0x18..0x1C, +0x1C..0x20, +0x20..0x24, +0x08..0x0C.
Verified 4/4 by two independent implementations (the swarm harness and a
clean-room reimplementation of save-garage's recipe). Stronger: blob 1 can be
rebuilt entirely from blob 0 and reproduces all four sample blob 1 files byte
for byte. Editor policy updated: blob 1 is fully recomputed on export for any
edited container (mirrors first, then +0x08, then +0x0C last). The preserve
byte-exact policy and the blob-1 part of the section 5.4 hardware experiment
are retired. What the hardware experiment still decides: whether the game
accepts edited payloads at all (game-side signing may exist, see D4).

## D2. SARC header corrections (from save-garage's validated derivation)
- Header field +0x10 for SARC containers is a flags word (0x180: encrypted +
  trailer present), NOT an extra header size. The ASAV header is 0x170 bytes
  for every container; the SARC ciphertext starts at +0x170. The "16-byte
  constant at 0x170" in the body is the first 16 bytes of ciphertext, not a
  header field. Track C/H payload offsets shift 16 bytes earlier accordingly;
  their shared-keystream conclusion stands and is now explained: the transform
  is standard AES-256-CTR with a fixed key and fixed counter, so the keystream
  is identical across saves.
- Header fields +0x18 and +0x1C are header-inclusive sizes: 0x170 + LZ4 stream
  length, and 0x170 + JSAV document length. The field-A delta puzzle in the
  body is dissolved.
- Header +0x150..0x15F decodes: autosave mark 0x10000, a list value, a
  completion float (70.29 in SARC0015), and the slot index (1 and 15, matching
  the container names).
- Parent folders match save-garage's published constants exactly (user folder
  0009000000000001, profile folder 00000000-0000-0000-0000-00007952987a).
- Anomaly kept on record: our SARC0001 carries ASAV version 1 (the value
  save-garage associates with PS5) inside an Xbox-family tree, yet its blob 1
  validates perfectly. Meaning OPEN.

## D3. SARC transform stack, corroborated (decoded in phase 2; see Addendum E)
Per save-garage (GPL-3.0, facts cited, no code copied): AES-256-CTR (fixed
key, fixed counter) over PKCS#7-padded raw LZ4 over a JSAV v3 JSON document;
the last 32 bytes are a keyed SHA-256 trailer (HMAC with pre-absorbed pad
states). The exact PKCS#7 pad lengths implied by our header sizes (3 and 5
bytes) match, which corroborates the stack on our samples. The four key values
are NOT in save-garage's repo: they enter as a user-supplied file,
fingerprint-checked against a published SHA-256 (origin: alfizari's
GTA-6-Save-decrypt, no licence). Final state (2026-12-20): the standalone editor recombines its embedded
XOR-split shares in memory at startup and fingerprint-checks the result; on
a pass both SARC payloads decode automatically, no key file needed. Copies
without the embedded shares (the Space variant) still need supplied key
material; without any verified material the SARC payloads remain sealed: no
decode, no edit, byte-identical export. Any candidate key file can still be
checked against the published fingerprint before use.

## D4. Where the gameplay data lives (proven by prior art; decoded and editable since phase 2)
Save-garage's decoded story JSAV carries the gameplay surface: money as
currency_cash capacity boxes under bank_checking and bank_savings plus a
wallet box, with four stat mirrors; garages, wardrobe, completion and
teleport data likewise. CoreyLyu76's economy model (checking cap 85,000
raised to 1,985,000; Family Savings 100,000 raised to 2,000,000; wallet cap
20,000) describes the same boxes on PS5. None of these fields exist in our
proven Xbox data (Settings JSON or Player record): the entire gameplay
surface lives in the SARC payloads. Since phase 2 the editor decodes them
(see Addendum E): the money model, inventories, vehicles, stats, story and
world panels are live. What stays gated is listed precisely in E8.

## D5. Settings key naming, final state
147 of 219 distinct Settings hashes are named in research/catalogs.json
(dictionary sources, each name re-verified by recomputing joaat; sentinels
are versionMajor and versionMinor). 72 hashes and the Player key 0x8107DB99
remain unnamed after a 6.28M-candidate extension pass with zero hits.

---

# Addendum E: Phase 2 (2026-12-20), SARC decoded

This addendum supersedes the body where they conflict. Sources: the decoded
block catalog (research/jsav-catalog.md and research/jsav-catalog.json), the
independent Phase 2 harness (research/phase2-harness-report.md, harness at
work/phase2/harness2.py), the Phase 2 format audit
(research/audits/phase2-audit-1-format.md), and section 6 of
research/prior-art-save-garage.md for the stack's origin. Section 4.4's
"Decode status: BLOCKED" is retired: the SARC payloads are decoded, mapped,
and re-encoded with proof on both samples. What Addendum D3 recorded as
corroborated is now PROVEN end to end, with one condition stated wherever it
matters: the decode and encode proofs run with fingerprint-verified key material
(see E1). The standalone editor supplies that material itself at startup
from its embedded XOR-split shares, so unlock is automatic there; copies
without the shares stay sealed until material is supplied, but the
transform is no longer unknown.

## E1. The SARC decode stack, PROVEN on both samples

The full stack, in file order, verified on SARC0001 and SARC0015 alike:

1. ASAV header, 0x170 bytes, exactly as Addendum D2 corrected it: the
   ciphertext starts at +0x170 (there is no 0x180 payload offset; the body's
   section 4.4 offsets for the transformed region shift 16 bytes earlier).
   Header fields +0x18 and +0x1C are header-inclusive sizes (see E6, register
   items 7 and 8, now closed).
2. AES-256-CTR with a fixed key and a fixed counter start, applied over the
   region from +0x170 to the end of the file minus the 32-byte trailer.
   Because key and counter never vary per file, the keystream is identical
   across saves, which is exactly the shared byte-wise pad that section 4.4
   measured (positional correlation at lag zero, identical ciphertext
   islands over unchanged plaintext). PROVEN: decryption with this
   construction yields a valid padded LZ4 block on both samples, and
   re-encryption reproduces the samples (E5).
3. PKCS#7 padding on the compressed block: pad length 3 in SARC0001 and 5
   in SARC0015. These are the lengths Addendum D3 derived from the header
   sizes; after decryption both samples show exactly those pad lengths,
   each byte equal to the pad length. PROVEN.
4. A raw LZ4 block (no frame header). Its length is header +0x18 minus
   0x170: 598,477 bytes in SARC0001 and 591,371 in SARC0015. PROVEN by the
   length fields matching the recovered streams on both samples.
5. A JSAV v3 document (layout in E2). Its length is header +0x1C minus
   0x170: 1,879,664 bytes in SARC0001 and 1,869,024 in SARC0015. PROVEN:
   the decompressed documents are exactly those lengths and parse fully.
6. A 32-byte trailer at the end of blob 0, a resumed-state SHA-256
   construction. Two SHA-256 states are given, an inner state and an outer
   state, each already advanced by absorbing one 64-byte block (the inner
   and outer pad blocks of an HMAC whose key material is folded into those
   states). The tag is computed as: resume SHA-256 from the inner state
   over the ASAV header plus the padded ciphertext (everything before the
   trailer), digest that, then resume SHA-256 from the outer state over
   that 32-byte digest; the result is the stored trailer. Each resumed
   pass counts the one pre-absorbed 64-byte block in its length. PROVEN:
   an independent implementation of this construction in the Phase 2
   harness reproduces the stored trailer on both samples, and a one-byte
   ciphertext flip makes the check fail (negative control in the harness
   report).

Key material handling, stated once and binding on this whole addendum: the
key values (the AES key, the counter start, and the two trailer states)
were supplied by the user for this work. They were verified before use
against the published SHA-256 fingerprint
b988fa760a79070220eefecbf274a5fc549f49d4d983a1d54cb6ac878ec09ebb and
reproduce it exactly. The values themselves are never written in this
project: not in this map, not in the catalog, not in the harness reports.
Every PROVEN label in E1 to E5 means proven with that supplied,
fingerprint-verified material in hand.

## E2. JSAV v3 layout, as mapped from the bytes

All of the following is PROVEN, measured identically in both samples
(jsav-catalog.md section 2):

- Header, 16 bytes: ASCII magic `JSAV`, u32 version 3, u32 code block
  count (38), u32 script block count (44).
- Index: 82 entries of 20 bytes each, in this field order: u32 block hash,
  u32 flag (1 in every entry of both samples), u32 zero, u32 offset, u32
  size. The index ends at byte 1656. Each entry's offset and size span
  exactly one body array element, and each entry's hash equals that
  element's inner block key (82 of 82 in both samples, harness check 25).
- Gap: 8 zero bytes between the index and the body.
- Body at offset 1664: the JSON text `{"CodeSaveBlocks":[` followed by
  CRLF, the code blocks joined by comma plus CRLF, `],` plus CRLF,
  `"ScriptSaveBlocks":[` plus CRLF, the script blocks joined the same
  way, then `]` plus CRLF plus `}`. CRLF is the block separator
  throughout. Inside blocks the JSON is compact (no spaces).
- Float spelling: every float in the body is written with exactly six
  decimal places.
- Tail: NUL padding after the closing brace brings the document to a
  multiple of 16 bytes (2 pad bytes in SARC0001, 9 in SARC0015).
- Block wrappers: each code block element is
  `{"$0x7a47cb05":{"$0x........":{...}}}` (wrapper key named
  CodeSaveBlock) and each script block element is
  `{"$0x24d043f2":{"$0x........":{...}}}` (wrapper named
  ScriptSaveBlock). Typed arrays appear as
  `{"$content":"int_array"|"int64_array"|..., "$data":[...]}` and single
  hashes as `{"$data":"0x........"}`.

Duplicate keys, a load-bearing fact for any editor: the body uses
duplicate keys. 14 objects hold the same key twice, 21 extra occurrences,
identical in both samples. A parse into plain dictionaries silently
drops those 21 occurrences; rebuilding from a dictionary-parsed document
differs from the original JSAV by exactly 777 bytes in both samples,
entirely explained by that loss (float spelling, separators, and index
rebuilding are exact; the loss is in the parse step, not the serializer).
Editing consequence, mandatory: SARC body edits are made as text-level
edits on the body bytes, or with a duplicate-preserving parser. A plain
dictionary round trip is a data-losing operation on this format.

## E3. Block catalog summary

The decoded JSAV carries 82 blocks: 38 CodeSaveBlocks and 44
ScriptSaveBlocks (counts PROVEN in both samples). Of the 82:

- 66 carry a dictionary candidate name (joaat dictionaries in
  research/dicts/, research/catalogs.json, the save-garage name map read
  as text, and shrddr symbol names hashed with joaat). A candidate name
  is a naming claim, not a proof of function, except where the decoded
  structure itself confirms the role.
- 2 more are identified by role from the decoded data itself:
  $0xd3f59a5e is the inventories section (21 inventories; the first two
  are the protagonists) and $0x0635cbd9 is the stats section.
- 14 are proven by the deep search (exact joaat recompute against the
  block names in ethanaldrich FORMAT.txt; see the addendum at the end of
  this section): UnlockInfo_2_0 $0x6df5d2cf, UnlockInfo_2_1 $0x7f587594,
  UnlockInfo_2_2 $0x038b7dfc, UnlockInfo_2_3 $0x84ca8078,
  UnlockInfo_FlagNew $0x148e710f, PlayerDiscoverables_2 $0xdbf71c51,
  Collectibles_2 $0xe4fcc5fa, OpportunityDataStorage $0xe576e2f2,
  WorldEvents_2 $0x749dffa7, ScriptFlowTaskLog $0xbb410330,
  ScriptCellphoneComms $0xc2789fda, ScriptCellphoneDynamicMessage
  $0xbc20f32c, ScriptVaultAchievementTracking $0xa9bfefa7,
  ScriptWorldEventSequence $0xc99f0815.

That is 82 of 82 blocks carrying proven names: 66 dictionary, 2
role-identified, 14 proven by the deep search. The full map (per-block
sizes in both samples, field paths, types, sample values, and per-block
change status across the two saves) lives in research/jsav-catalog.md and
research/jsav-catalog.json and is not duplicated here. One catalog fact
matters for E6: the Garages block ($0x72194fcc) holds two empty arrays in
both samples, so no populated garage row has ever been observed in this
project's data.

Deep-search addendum (2026-12-21): the 14 deep-search block names above
come from research/deepsearch/REPORT.md, each proven by exact joaat
recompute against the block list in ethanaldrich's gta6-save-editor
FORMAT.txt (names from the game). The same pass named vehicle models
from the vehicle record blob: in each vehicle record, the Saved data
blob ($0x08ccb621) carries a u32 LE model hash at offset 20 and a u32 LE
spec hash at offset 16, and the model hash at offset 20 names the model
through the proven vehicle table (research/dicts/vehicles.tsv, 324
models, every hash recompute-verified). Correction to the deep search
report: its claim that both offsets recompute exactly for all 14 records
is inaccurate for one record, the Elegy edition car. For that record
offset 20 is 0x88093e1b, which is not in vehicles.tsv and is not
joaat(elegy); it is the GTA+ Elegy edition model (prior art on disk:
research/prior-art/astraxo-gta6-save-editor/engine/sgx/garagedata.py,
garagevariants.py and garage.py, corroborated by offset 16 in both
samples), and its offset 16 is 0x6e011784 = joaat(elegy_base_spec): the
spec hash follows the base model (elegy), not the edition model's own
name. For the other 13 models, model and base model coincide and both
offsets recompute exactly as originally stated. The editor names
vehicles from offset 20 only, and its vehicle table carries one sourced
extra entry, 0x88093e1b = elegy (GTA+ edition), from the astraxo prior
art above.

## E4. The money model, verified and corrected on real data

All PROVEN against the decoded saves unless a line says otherwise
(jsav-catalog.md section 5). The save-garage model of section 6 of
research/prior-art-save-garage.md was the hypothesis; the data confirmed
most of it and corrected the rest.

Inventory row format: inventories sit in section $0xd3f59a5e under
$0x789bdd41 (21 inventories). Each inventory has a main list
($0xfc8f2620) of six parallel arrays (Guids, ParentGuidIndices, ItemIds,
SlotIds, Quantities, EquippedFlags) plus a ParentGuids array
($0xd558e4da). One array index across the six parallel arrays is one
inventory row. The GUID arrays are carried as int64 typed arrays
(`$content` "int64_array"; the Quantities array is likewise an int64
typed array, harness-verified at $0xe3fead7a). Money rows are rows whose
ItemId is joaat(currency_cash) = 0x7c407083; each money row hangs under a
box item, which hangs under an account item, which hangs under the root
item sp_player (0x48c58e62). SARC0001 holds 676 currency_cash rows (675
in inventory 0, 1 in inventory 1), every one under a box item at slot
slotid_currency_cash_container.

Accounts and boxes:

- bank_checking (account item 0x33d93b8c = joaat(bank_checking)). Tier
  boxes present: 85,000 (holding 29,595 in SARC0001, 29,087 in
  SARC0015), 400,000 (holding 356,175), and 1,500,000 (holding 667
  stacked rows that sum to 999,499,999). The 15,000 tier box is absent.
  The three present tiers sum to exactly 1,985,000, which is where the
  prior art's raised checking figure comes from; the full four-tier
  ladder sums to 2,000,000. Correction to the simple cap story: 85,000
  is one tier box, not the account cap. Only the first row of the
  400,000 and 1,500,000 boxes counts toward the spendable stat mirror
  (below); the 667 stacked rows in the 1,500,000 box are an editor-style
  fill, and the checking ledger's last balance (999,885,769) counts all
  of them.
- bank_savings (account item 0x3cc125de = joaat(bank_savings), the
  Family Savings account, inventory 0 only). Boxes present: 5,000 (full),
  95,000 (full), 400,000 (full), and 500,000 (full), totaling exactly
  1,000,000 in the sample. The 1,000,000 box is absent. The ladder sums
  to 2,000,000 (the two native boxes 5,000 + 95,000 = 100,000, plus
  400,000 + 500,000 + 1,000,000); this save uses the ladder up to the
  500,000 box.
- Wallet, CORRECTED: the shape in the prior art is right but the names
  are not joaat(wallet). The account item is currency_container_wallet
  (0x7b78a969) and its box is currency_container_wallet_001
  (0xed7f9a66), holding one currency_cash row each at slot
  slotid_currency_cash_20000 (0xf8248dc6). The cap is 20,000, CONFIRMED
  by the slot name and by both balances sitting under it: 19,667 for
  inventory 0 and 7,666 for inventory 1, identical in both samples.
- BuckMe pending: item 0x72151ac3 under the banks root holds one
  currency_cash row of 1,900 at slot slotid_currency, inventory 0, in
  both samples. It is counted in owner 1's bank mirror below.

Stat mirrors: the stats section ($0x0635cbd9) carries a base-name table
($0x50983a95, 386 entries). The money mirrors sit at these base indices,
all CONFIRMED at the exact index:

- 262, moneyownednowbank: per-owner first-row sums. Owner 1 in SARC0001
  is 1,887,670, exactly 29,595 + 356,175 + 1,500,000 (the first rows of
  the three checking boxes) + 1,900 (the BuckMe pending row).
- 265, moneyownednowpocket: 19,667 (owner 1) and 7,666 (owner 2), equal
  to the wallet rows exactly.
- 266, moneyownednowstash: 0 for both owners. No property_storage
  currency_cash rows exist in either save, so 0 is consistent; the
  safehouse stash box itself is not found as a populated row.
- 274, moneyownednow: the combined mirror, equal to bank plus pocket per
  owner, exact for both owners (owner 1: 1,907,337 = 1,887,670 +
  19,667; owner 2: 1,897,246 = 1,889,580 + 7,666). SARC0015 tracks the
  single money change between the saves (minus 508 in the 85,000 box)
  exactly through indices 262 and 274.
- 275, moneyownednowsavings: owner 1 is 1,000,000, exactly the savings
  box total.

Two anomalies, recorded as observed and unexplained: owner 2's savings
mirror (index 275) reads 500,000 although inventory 1 has no savings
boxes at all; and owner 2's bank mirror (index 262) reads 1,889,580,
which is owner 1's 1,887,670 plus an offset of 1,910 that no box data in
either save explains. Neither anomaly blocks the model; both are stated
so no editor treats the mirrors as a pure function of the boxes.

Ledgers: ScriptBankLedger ($0x6296c122) is present. Its checking ledger
keeps the last 100 entries with last balance 999,885,769 in SARC0001
(999,885,261 in SARC0015, tracking the minus 508). Its savings ledger
has 15 entries with last balance 600,000 in both samples, which does not
equal the savings stat mirror. The ledger is a transaction history, not
a mirror, and no editor should reconcile one against the other.

Editing consequence: a money edit that changes a box quantity must also
update the affected mirrors (262, 265, 274, 275 as applicable) to stay
consistent with the game's own bookkeeping, subject to the two anomalies
above. The Phase 2 harness edit (E5) deliberately changed one box
quantity only, to isolate the container proof; mirror reconciliation is
editor policy, and the Phase 2 editor's own export does reconcile the
derived mirrors (Phase 2 audit 1).

## E5. The encode path, PROVEN

All results below are from research/phase2-harness-report.md and
research/audits/phase2-audit-1-format.md. The harness is an independent
implementation (its own AES-256-CTR, LZ4, resumed-state SHA-256, Jenkins
checks, and JSAV index checks), written from this map, not from the
library under test.

- JSAV rebuild: rebuilding the JSAV from the original body bytes
  reproduces the original JSAV byte for byte, for both samples.
- Zero-change re-encode: re-encoding each decoded JSAV while reusing the
  original LZ4 block reproduces the sample blob 0 byte for byte for both
  SARC containers (SHA-256 identical to the samples), and the rebuilt
  four-container set passes the full harness at 87 of 87 checks. The
  container has no per-file randomness: fixed key and counter, a
  deterministic trailer, and deterministic header checksums give an
  unchanged JSAV exactly one correct encoding.
- Blob 1 rebuild: the blob 1 rebuild reproduces all four sample blob 1
  files byte for byte (Player, SARC0001, SARC0015,
  SettingsProfileSettings).
- Edited re-encode: one money value in SARC0015 was changed at the body
  text level in a duplicate-key-safe way (the unique token for the
  85,000-tier box quantity, 29,087 to 29,587, a length-preserving
  one-byte change), the JSAV rebuilt from the edited body bytes, and the
  container re-encoded with fresh LZ4 compression and a rebuilt blob 1.
  The independent harness verifies the edited set at 87 of 87 checks,
  exit code 0. A duplicate-key-aware leaf diff of the decoded bodies
  (211,308 leaves on each side) shows exactly one leaf changed, the
  intended money value; the other three containers in the edited set are
  byte-identical to the samples, and exactly 2 of the set's 12 files
  differ (SARC0015 blob 0 and blob 1). Negative controls in the same
  report behave as required: a one-byte ciphertext flip fails the
  trailer check, and a blob 1 +0x04 flip fails exactly the size-mirror
  check.
- Editor export: the editor's own exported edited set also passes the
  independent harness at 87 of 87 (Phase 2 audit 1), including its
  derived mirror updates.
- Scope note, stated plainly: byte identity is a property of the
  zero-change case only. Fresh LZ4 compression makes different match
  choices across the whole stream (the edited SARC0015 blob 0 grew from
  591,776 to 606,640 bytes), so an edited file is not byte-identical
  outside the changed region. What the edited path guarantees, and what
  the harness proves, is decode-equality: the edited container decodes
  to a JSAV differing from the original in exactly the intended leaves,
  with every integrity construction verifying under an independent
  implementation.

## E6. Register and gated-table updates

Section 7 register:

- Item 7 (size-like field A, blob 0 +0x18): CLOSED. The field is
  0x170 + the raw LZ4 stream length, proven on both samples
  (598,845 = 368 + 598,477; 591,739 = 368 + 591,371), and the edited
  re-encode's new +0x18 (606,605 = 0x170 + its fresh LZ4 stream length)
  verifies the rule on a third, synthetic value.
- Item 8 (logical size field, blob 0 +0x1C): CLOSED. The field is
  0x170 + the JSAV document length; the decoded JSAVs are exactly
  1,879,664 and 1,869,024 bytes, matching 1,880,032 and 1,869,392 minus
  368 in the two samples.
- Item 18 (SARC payload transform): CLOSED. The transform is the E1
  stack: AES-256-CTR with a fixed key and fixed counter over a
  PKCS#7-padded raw LZ4 block over a JSAV v3 document, sealed by the
  resumed-state SHA-256 trailer. Decode and encode are both proven on
  both samples (E1, E5). The section 4.4 model (shared byte-wise pad
  over compressed plaintext) was the same construction seen from
  outside; the combining operation question is settled by the CTR
  construction itself.
- Item 15 (Player pair table semantics): stays OPEN, with a negative
  result now recorded. The Phase 2 cross-reference
  (research/jsav-catalog.md section 7) checked the fully decoded JSAV
  for any correspondence and found none: the record key 0x8107DB99
  occurs nowhere in either JSAV (not as a block hash, not as a JSON key
  in hex or decimal, not as a raw little-endian u32, and not in any of
  the three stats tables: 386 base names, 3,763 qualifiers, 239
  owners); the pair ids do not work as stat base indices (1120 to 1124
  and 1200 exceed the 386-entry base table, and the in-range ids hold
  none of the paired values); and no pair value matches any money
  mirror, box amount, or ledger balance. The only link the data
  supports is timing: the Player container's timestamp sits between the
  two SARC saves, 12 minutes before SARC0015. The blocker is unchanged:
  a second Player blob at a different gameplay state.
- Item 16 (Settings hash key meanings): its Settings half is unchanged
  by Phase 2. The naming state of Addendum D5 stands (147 of 219
  distinct Settings hashes named, each re-verified by recomputing
  joaat) and the item stays OPEN. Phase 2 named JSAV blocks, which is a
  different namespace; the unnamed inner field keys inside JSAV blocks
  are recorded structurally in the catalog without invented names, the
  same discipline section 4.3 applies to Settings.

Section 8 gated table:

- "Any SARC content read or write" moves from gated to PROVEN WITH
  KEYS: reading, editing, and writing SARC content (story state, money,
  inventories, stats, and the other cataloged blocks) is proven at the
  container level, conditional on the fingerprint-verified key material
  of E1. The standalone build carries that material as embedded XOR-split
  shares and unlocks automatically on load; no key value appears in the
  file in any tested encoding (extraction scan, see
  research/final-fix-report.md). Copies without the shares (the Space
  variant) stay sealed until material is supplied there.
- "SARC payload size changes and recompression" likewise moves from
  gated to PROVEN WITH KEYS: the edited re-encode changed the LZ4
  stream length and the total file size, updated +0x18, +0x1C, +0x168
  and the blob 1 mirrors, and passed 87 of 87 (E5).
- What remains gated, precisely:
  - Garage row creation: the Garages block holds two empty arrays in
    both samples; no populated garage row has been observed, so the row
    schema for adding a vehicle to a garage is unproven.
  - Weapon schema: no weapon row construction is proven in the decoded
    data mapped by this project; adding or building weapons stays
    gated until a populated schema is mapped and verified.
  - Collectible totals: no collectible counter set has been verified
    end to end against the decoded blocks; totals stay gated.
  - Container creation from scratch: unchanged. Folder identity,
    version folder semantics, and slot creation are still unproven
    (register items 19 and 20 in their remaining parts); cloning an
    existing container and editing inside it is the only supported
    creation path.
  - The hardware acceptance question: see E7. No write of any kind is
    presented as load-guaranteed until it is answered.

## E7. The remaining decisive unknown

Everything in the files now verifies. Decode is proven, the layout is
mapped, the money model is verified on real data, and an edited save
re-encodes and passes an independent 87-check harness with exactly the
intended change and no other. None of that answers the one question
Phase 2 cannot settle at a desk: whether the game, or a PC port reading
these containers, accepts an edited SARC save on load. The binary's
white-box signing subsystem is untested by anything in this project; a
load-side check beyond the constructions proven here (the trailer, the
header checksum, and the blob 1 hashes) would only be visible at load
time. This is the section 5.4 experiment, narrowed by Addendum D and by
this addendum to its last open half.

The decisive experiment: load the harness-produced edited set at
work/phase2/harness/edited-set (or an editor export of the same kind) in
the actual port and observe. If it loads, the E1 constructions are the
complete load gate as far as the files can show, and SARC editing stands
as proven end to end. If it fails, the failure is load-side and
game-side, the file-level map stands as written, and the next hunt is in
the binary, not in the save format.

# Addendum F: Change car (2026-12-21), the vehicle-record identity write

The Vehicles panel now carries a Change car dropdown on every vehicle
record. This addendum records the write it performs and the proofs
behind it. All counts below were recomputed on the two sample
containers (SARC0001 and SARC0015, 14 vehicle records each, 28 records
in total) with the editor build that ships the feature.

## F1. The record layout the write relies on

A vehicle record is an element of the array at key $0x74b31be3 in the
vehicles block ($0x7e56d644). Its Saved data field ($0x08ccb621) is a
{"$content":"char_array","$data":[...]} object whose $data array is the
record blob, one number per byte. Inside the blob:

- bytes 16-19 hold a u32 LE spec hash;
- bytes 20-23 hold a u32 LE model hash.

The model hash is the key of the proven vehicle table (325 entries: the
324 vehicles.tsv models plus the sourced GTA+ Elegy edition entry). The
spec hash is joaat(model + "_base_spec"), where joaat is the
case-sensitive Jenkins one-at-a-time hash over the ASCII bytes of the
string and model is the internal model name from the table.

Gate result: for all 28 sample records, the u32 LE at offset 20 equals
the record's model hash and the u32 LE at offset 16 equals
joaat(model + "_base_spec"), 28 of 28 on both checks. The string joaat
used for this was itself proven first: joaat("carbonrs") = 0x00abb0c0,
and it reproduces all 324 table name/hash pairs, 324 of 324. The
editor's existing joaatSigned over ASCII byte arrays with seed 0 was
also proven equal to the string joaat on every model name and every
model + "_base_spec" string, 650 of 650.

## F2. The GTA+ Elegy edition exception

One table entry is an edition, not a base model: model hash 0x88093e1b,
shown as "elegy (GTA+ edition)". Its spec hash does not follow the
edition name. For this entry the spec is computed from the base model:
joaat("elegy_base_spec") = 0x6e011784, while the model hash written at
offset 20 is 0x88093e1b itself. Both sample containers carry this
record (index 3 in each), and it satisfies F1 only under this rule. In
the editor's dropdown data the entry's model name is "elegy", which is
what makes the general rule produce the right spec with no special
case in the write path.

## F3. The record checksum is CRC32 of the blob

The record's Checksum field ($0x5405a4f4) is the CRC32 of the record
blob bytes. Prior art on disk states and enforces exactly this:
research/prior-art/astraxo-gta6-save-editor/engine/money.py:339 ("$0x5405a4f4
is the CRC32 of the bytes"), money.py:1468 (save verification recomputes
zlib.crc32 over the $data bytes and fails the save if it differs from
$0x5405a4f4), and its test suite asserts the equality on real records
(engine/test_neon_vehicles.py:1963). The CRC32 is the standard
reflected CRC-32 (polynomial 0xEDB88320, init and final XOR 0xFFFFFFFF),
the same function as zlib.crc32 and the same function as the editor's
own crc32 (used until now only for ZIP entries); the two
implementations were cross-checked against each other and against the
stored values.

Gate result: for all 28 sample records, CRC32 of the blob bytes equals
the stored $0x5405a4f4, 28 of 28. Any write that changes blob bytes
without recomputing this field leaves a record whose stored checksum
no longer matches its bytes, so the Change car write always recomputes
it.

## F4. The write, as one atomic action

Choosing a car in the dropdown performs exactly three value changes,
and nothing else:

1. the new model's spec hash (F1, with the F2 rule) as u32 LE at blob
   bytes 16-19;
2. the new model's hash as u32 LE at blob bytes 20-23;
3. the Checksum field ($0x5405a4f4) set to CRC32 of the new blob (F3).

The three changes are applied as ONE bundled change record, not as
separate edits. The change record uses a dedicated loc.kind
("sarcveh", following the panel's existing "sarcadd" precedent for
bundled actions) whose loc carries both text spans (the whole $data
array value and the checksum scalar) plus the complete old and new
values for both. Applying it splices both spans into the section text
in a single pass (the existing multi-span splice helper, descending
offset order) and stores the result with one text write, so no
intermediate state with a new car and a stale checksum, or the reverse,
ever exists in the working copy. Undo, redo and Timeline revert call
the same apply function with the old or new value pair, so they also
move the blob and the checksum together; a half-applied Change car is
not reachable through the UI. The whole $data array is the splice unit
for the blob span: the sample $data texts are canonical compact JSON
(verified 28 of 28), so re-serializing the array changes only the
intended byte tokens.

Properties of the write:

- Risk class: caution, the panel's class for vehicle identity changes.
  It never lands in game-breaking, so it cannot block export.
- The record ID ($0x1b60404d) never changes; only bytes inside the
  record and its checksum move. The inventory list-2 row that
  references the record names the record ID, so no derived inventory
  edit is needed.
- Choosing the car the record already is, is a no-op: no change
  record is created.
- A record whose blob is shorter than 24 bytes is refused with a
  message and no write: bytes 16-23 would fall outside the blob and
  assigning them would extend the record.
- The change appears in the undo stack, the edit Timeline and the
  risk manifest with the label "<container> vehicle <n> change car
  <old car> -> <new car>", with the old and new car names as the
  record's displayed values and a note describing the write.
- Container-level integrity on export is unchanged: the edited
  section text flows through the normal SARC rebuild, which recomputes
  the JSAV index, header checksum and trailer as for any other edit.

## F5. The dropdown data

The dropdown lists all 325 table entries grouped by vehicle category
in spawner order (25 categories; the one empty category is not
rendered), built from work/changecar/categories.json, whose model keys
and names were verified identical to the editor's vehicle table, 325
of 325. Each option shows the display name with the internal model
name in parentheses, and the record's current car is pre-selected.
Category names are game data and are shown untranslated, like model
names elsewhere in the panel. Only the feature's own UI strings (the
"Change car" label, one intro sentence and the short-record refusal)
go through the panel's localization, appended to the string table in
the append-only position so every locale stays index-aligned.


# Addendum G: save slots are independent containers, and the editor's container dropdown (2026-12-21)

## G1. One profile set, several independent save slots

A loaded save set is one profile folder holding several containers.
Two of them are profile-level and shared by the whole set:

- Player, the small player record.
- SettingsProfileSettings, the profile settings JSON.

Every SARC container in the set (flag 3, for example SARC0001 and
SARC0015) is a separate, independent story save slot. The slots share
the profile containers, but their story data is fully independent:
each slot carries its own money, inventories, vehicles, stats and
progress. In the reference sample set the two slots were saved three
days apart and differ, among other things, by one money movement of
508 in the first checking box (29,595 in SARC0001 against 29,087 in
SARC0015). The number in a SARC name is a slot identifier, not a
count of saves. Which slot a game treats as its autosave cannot be
proven from the files alone.

## G2. How the editor scopes editing to the selected slot

The editor shows a container dropdown between the action bar and the
tab row, listing every loaded container by name with its kind (save
slot, player record, profile settings), its version folder, its size,
and, for a save slot, the stored completion percentage from its ASAV
header. The dropdown drives the panels below it:

- A save slot selected: the tab row presents that slot's story
  sections (Characters, Economy, Inventory, Mods, Stats, Garage,
  Weapons, Story, World, Collectibles, Completion, and the economy
  presets), and every one of them reads and edits only that slot.
- Player selected: only the Player panel is presented.
- SettingsProfileSettings selected: only the Settings panel (and the
  settings presets) is presented.

Set-level tools (Summary, Containers, Compare, Timeline, Export,
Integrity, Vault, Report, About) stay in the tab row for every
selection. The Containers panel shows the selected container only,
because it carries the per-container byte tools. The Compare panel's
SARC money merge targets the selected slot and names it in its
header. Chaos tools, which edit only Player and Settings fields, are
offered only while one of those two containers is selected.

Every editing panel carries a badge in its header naming the
container it edits, and the badge follows the selection. Edit records
have always carried their container name; the Timeline and the export
manifest print it in front of every change, so a change always names
the slot it touched.

Edits are stored per container, so switching slots never moves or
loses an edit: each slot keeps its own changes, and the panels show
each slot's own current values when it is selected again. Export
always writes the complete set. A slot the user never edited exports
byte-identical, proven on the sample set: editing SARC0015's first
checking box changed exactly 5 leaves in SARC0015 (the box and its
four derived totals) and 0 of the 215,547 leaves in SARC0001, and the
later SARC0001 edit left SARC0015's decoded body untouched. A set
with a single SARC behaves exactly as before, with that slot selected
by default.
