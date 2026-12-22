# Nyami Community Crackme: Multi-Core License Vault

A multi-file Python crackme protected end to end with the Nyami obfuscator. Five independent validation cores are stored as Hexahue color-mosaic PNG images, each containing a separate signed Nyami artifact. A Nyami-protected coordinator decodes the images, verifies both image and decoded-source hashes, stages each signed worker source for the run, launches all five cores as isolated processes, and combines the verdicts. Each core verifies one 32-bit block of the credential, and a final seal binds all five blocks together.

## Requirements

- Windows x64
- Official CPython 3.14.x (built and tested on CPython 3.14.6)
- Python packages matching the Nyami build environment:
  - `cryptography==49.0.0`
  - `pycryptodome==3.23.0`
  - `pyzstd==0.19.1`
  - `psutil==7.2.2`
  - `astor==0.8.1`
  - `numpy==2.5.1`
  - `Pillow==12.3.0`

Each artifact boots a hardened Nyami native kernel. Decoding the five mosaics and starting all six protected processes can take 30 to 90 seconds on a busy machine. Wait for `ACCESS GRANTED` or `ACCESS DENIED` before assuming it has hung.

## Run

```powershell
py -3.14 -I main.py
```

Then enter the key at the prompt. You can also pass it directly:

```powershell
py -3.14 -I main.py "NYAMI-XXXXXXXX-XXXXXXXX-XXXXXXXX-XXXXXXXX-XXXXXXXX"
```

## Credential format

```text
NYAMI-XXXXXXXX-XXXXXXXX-XXXXXXXX-XXXXXXXX-XXXXXXXX
```

Each `X` is a hexadecimal digit (`0-9`, `A-F`). Each of the five 8-digit blocks represents one unsigned 32-bit value. The lowercase form is accepted too.

## Bundle layout

| File | Role |
| --- | --- |
| `main.py` | Obfuscated coordinator. Parses the key, pins the SHA-256 of every worker image and decoded worker source, decodes the Hexahue mosaics, stages each signed worker source in a per-run temporary directory, starts all cores, and combines verdicts. |
| `workers/vm.png` | Hexahue mosaic containing the signed Nyami `MIRAGE` core, validates block 0. |
| `workers/feistel.png` | Hexahue mosaic containing the signed Nyami `HALCYON` core, validates block 1. |
| `workers/automaton.png` | Hexahue mosaic containing the signed Nyami `LABYRINTH` core, validates block 2. |
| `workers/field.png` | Hexahue mosaic containing the signed Nyami `ABYSS` core, validates block 3. |
| `workers/seal.png` | Hexahue mosaic containing the signed Nyami `SIGIL` core, validates block 4. |

Do not edit the artifacts or images. Each worker self-verifies its Nyami signature, and `main.py` rejects any image whose SHA-256 does not match the pinned value or whose decoded source hash differs. The temporary staging directory is removed when the run ends. If a file is changed or missing, restore the original bundle.

## Goal

Recover the single key that makes all five cores accept and the coordinator print `ACCESS GRANTED`. Reverse engineering, instrumentation, and bypassing checks in your own copy are fair game for study, but a valid key is the intended solution.

Put writeups and recovered keys behind spoiler tags when sharing with the Nyami community.
