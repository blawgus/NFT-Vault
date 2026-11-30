# NFT Vault for the Commodiesel 75

A vault program for the **NFT Expansion** of the Commodiesel 75. Turn the fish and manifest items you drop in the NFT hopper into private keys, keep them in one file, and claim or redeem them one at a time or in bulk. The secret keys never appear on screen.

![NFT Vault screens](docs/screenshots.png)

## Install

1. Open [`nftvault.cdsl`](nftvault.cdsl), click **Raw** and copy everything.
2. On the Commodiesel, type `edit vault.lua`, paste, and save.
3. Type `run vault.lua`.

You need an NFT Expansion in the computer. A keyboard or a joystick works for the controls.

> **Only copy the vault from this page.** A changed copy could quietly send your keys to someone else, and anyone who has a key can take the item. If someone shares a "better version", compare it with this one first.

## Controls

| Action | Keyboard | Joystick |
|---|---|---|
| Move | Up / Down or W / S | Stick |
| Choose | Enter or Space | A |
| Back, or stop a bulk job | Escape or Backspace | B |

Whenever you have to type a key or a file name, the program switches to the terminal. It wipes the terminal straight after you press Enter.

## What it does

| Menu | What it is for |
|---|---|
| **Items** | The items in your keys file. Open one to see its info (kind, when it was minted, its public key, which is safe to share) and press Enter to redeem it. |
| **Listen** | While this screen is open, every item dropped in the hopper becomes a key and is saved straight away. |
| **Claim** | **One key**: make a key someone gave you yours. **Keys file**: claim every key in a file you were given. **Renew my keys**: give all your own items new secret keys; the old keys stop working. |
| **Redeem** | Take items out. **One key**: a key you type. **Keys file**: every key in a file. **All my items**: everything in your keys file. |
| **Look up key** | Type any private or public key to see its info and public key. |
| **Sync vault** | Makes your keys file match your vault. See below. |

**Claiming vs. redeeming:** claiming swaps a key you were given for a new secret one that only you know, and the item stays in the vault. Redeeming takes the item out of the vault.

## Files

| File | What is in it |
|---|---|
| `keys.txt` | Your keys, one per line, with the item name after a `#`. Keep this file private. |
| `keys_old.txt` | Keys that are no longer in your vault, moved here by Sync. Nothing is ever deleted. |

A keys file you give to Claim or Redeem has one key per line. Anything after the key is ignored, as are empty lines and lines starting with `#` or `--`.

**Sync** adds the keys of items in your vault that are missing from `keys.txt`. It also moves keys that are no longer in your vault, because someone redeemed or claimed them, to `keys_old.txt`. If the vault can't be read, Sync changes nothing.

> **Anyone at the computer can `read` your files.** Lock the terminal with `os.lock(password)` on shared computers, and never share `keys.txt` itself. To show someone what you own, give them the **public key**.

## Settings

Change these at the top of the file (`CONFIG`):

| Setting | Default | What it does |
|---|---|---|
| `KEYS_FILE` | `"keys.txt"` | Where your keys are saved |
| `OLD_FILE` | `"keys_old.txt"` | Where Sync moves keys that are no longer in your vault |
| `REDEEM_GAP` | `0.5` | Seconds between items in a bulk redeem |
| `CLAIM_GAP` | `0.2` | Seconds between claims in a bulk claim |
| `SOUND` / `VOLUME` | `true` / `0.25` | Sound effects |
| Colours | graphite / violet | Palette numbers for the theme |

Upgrading from an older version that used `nft_keys.txt`? On first run your keys are copied to `keys.txt`, and the old file is left where it was.
