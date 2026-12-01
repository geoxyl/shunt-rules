# shunt-rules

## Shadowrocket

Shadowrocket (shadowrocket/unified.conf) — Works Out of the Box
- How to use on a fresh device: Open unified.conf on GitHub, tap Raw to copy the [https://raw.githubusercontent.com/](https://raw.githubusercontent.com/)... URL, then go to Shadowrocket → Config → + and download it directly from that URL.
- Bonus perk: Because you imported it via its raw GitHub URL, Shadowrocket remembers the link—whenever you edit unified.conf on GitHub later, you can simply long-press the config in Shadowrocket and tap Update.

## PassWall
PassWall 2 (passwall/01-*.txt ~ 07-*.txt) 
In PassWall 2's LuCI interface (Services → PassWall 2 → Shunt Rules), every shunt rule splits rules into two separate input boxes: Domain List and IP List.
- If you paste IP rules (geoip:cn, geoip:private, 192.168.0.0/16) into the Domain List box, PassWall 2 will reject them or fail validation.
- How to format your .txt files cleanly: Divide each file with clear comment headers (# --- Domain List --- and # --- IP List ---) so you can copy each half straight into its matching LuCI box during setup.
