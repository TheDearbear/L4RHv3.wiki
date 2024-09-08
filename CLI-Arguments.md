| Argument | Example | Description |
| --- | --- | --- |
| --wide-pointer | --wide-pointer | Changes pointer length from 32 bits to 64 bits |
| --subnests | --subnests="mw.pc.subnests_v3.json" | Specifies name of subnests file to use |
| --output | --output="L4RH.disasm.json" | Specifies custom path for out file (Only one input file must be specified) |
| --decode | --decode | Runs script in decoding mode (Binary -> Raw values in JSON) |
| --encode | --encode | Runs script in encoding mode (Raw values in JSON -> Binary) |
| --disassemble | --disassemble | Runs script in disassembling mode |
| --assemble | --assemble | Runs script in assembling mode \| **not yet fully implemented** |
| --print | --print | Runs script in printing mode \| **not yet implemented** |
| --compress-threshold | --compress-threshold=64 | Specifies minimal size (in bytes) of chunk's data required to compress it. Default value: 150. \| **Decode only** |
| --even-broken | --even-broken | Tries to decode invalid chunk at the end of file (if present) \| **Decode only** |
| --export-paddings | --export-paddings | Enables writing of paddings to result JSON in disassembling mode (Use for debug only) |
| --pretty-print | --pretty-print=2 | Pretty-printing output JSON files. Allows specifying size of indent |