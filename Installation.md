# System Requirements #
xdpdf is currently built on the following software versions:
  * Microsoft Exchange Server 2010 SP1
  * .NET Framework 3.5
xdpdf will work on Exchange Server 2010 without SP1 or Exchange Server 2007, however the DLL will likely need to be recompiled against the local versions of Microsoft.Exchange.Data.Common and Microsoft.Exchange.Data.Transport

# How to Install #
  1. Copy xdpdf.dll and xdpdf.config to a directory on the mail server
  1. Set [configuration](Configuration.md) options, creating the LogPath and QuarantinePath directories
  1. In the Exchange Management Shell on the Exchange server, run 'Install-TransportAgent -Name xdpdf -AssemblyPath drive:\path\to\dll\xdpdf.dll -TransportAgentFactory xdpdf.xdpdfFactory'
  1. In the Exchange Management Shell on the Exchange server, run 'Enable-TransportAgent -Identity xdpdf'
  1. In the Exchange Management Shell on the Exchange server, run 'Restart-Service MSExchangeTransport'
  1. Monitor LogPath for log files, and QuarantinePath for quarantined files

# Uninstallation #
  1. In the Exchange Management Shell on the Exchange server, run 'Disable-TransportAgent -Identity xdpdf'
  1. In the Exchange Management Shell on the Exchange server, run 'Uninstall-TransportAgent -Identity xdpdf'
  1. In the Exchange Management Shell on the Exchange server, run 'Restart-Service MSExchangeTransport'
  1. Delete xdpdf files as desired