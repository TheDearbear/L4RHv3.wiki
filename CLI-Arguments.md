| Argument | Example | Description |
| --- | --- | --- |
| --wide-pointer | --wide-pointer | Changes pointer length from 32 bits to 64 bits |
| --subnests | --subnests="mw.pc.subnests_v3.json" | Specifies name of subnests file to use |
| --output | --output="L4RH.disasm.json" | Specifies custom path for out file |
| --decode | --decode | Runs script in decoding mode |
| --encode | --encode | Runs script in encoding mode \| **not yet implemented** |
| --disassemble | --disassemble | Runs script in disassembling mode |
| --assemble | --assemble | Runs script in assembling mode |
| --print | --print | Runs script in printing mode \| **not yet implemented** |
| --compress-threshold | --compress-threshold=64 | Specifies minimal size (in bytes) of chunk's data required to compress it. Default value: 150. \| **Decode only** |
| --even-broken | --even-broken | Tries to decode invalid chunk at the end of file (if present) \| **Decode only** |