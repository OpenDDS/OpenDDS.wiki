* `ValueWriter` implementations: `JsonValueWriter`, `Xcdr2ValueWriter`, `PrinterValueWriter`
* `ValueReader` implementations: `JsonValueReader`
* Existing `vread` and `vwrite` functions

|          | Static type (generated)| Dynamic type  |
|----------|------------------------|---------------|
|`vwrite`  | Full, KeyOnly          | Full          |
|`vread`   | Full, KeyOnly          |               |