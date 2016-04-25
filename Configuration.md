# Configuration #
The configuration file contains the following settings:

**Logging [True|False]:** Enable or disable logging globally

**Loglevel `[0 - 2`]:** Specify the log level:
```
0) Log only malicious PDFs
1) Log start, end and PDF processing details for each email
2) Verbose; detailed logging (recommended for testing purposes only)
```

**LogPath `[drive:\path`]:** Path to the log directory.  It should already exist. xdpdf will create one log file per day within this directory

**QuarantinePath `[drive:\path`]:** Path to the quarantine directory. It should already exist. xdpdf will create one subdirectory per email containing a potentially malicious PDF, and place the unmodified PDF file(s) within.

**Keywords `[string list`]:** Keywords should be of the form _/Keyword_, noting the leading slash and case correctness according to the PDF spec

**ScanAllAttachments `[True|False`]:** If _True_, xdpdf will use its internal PDF file magic. If _False_, it will believe the file extension or MIME type supplied by Exchange.

# Configuration Changes #
In order to make configuration changes to a running instance of xdpdf, use the following steps:
  1. In the Exchange Management Shell on the Exchange server, run 'Disable-TransportAgent -Identity xdpdf'
  1. In the Exchange Management Shell on the Exchange server, run 'Restart-Service MSExchangeTransport'
  1. Make changes to the configuration file
  1. In the Exchange Management Shell on the Exchange server, run 'Enable-TransportAgent -Identity xdpdf'
  1. In the Exchange Management Shell on the Exchange server, run 'Restart-Service MSExchangeTransport'