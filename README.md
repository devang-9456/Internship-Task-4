# Internship-Task-4
Firewall Setup &amp; Use on Windows/Linux

Tools Used
  Windows Defender Firewall with Advanced Security
  Command Line Utilities: netstat, PowerShell commands

Implementation Steps

  Windows Firewall Configuration
    Access Firewall Settings
      Open Windows Security → Firewall & network protection → Advanced settings
      Alternatively, run wf.msc from Run dialog.

    List Current Rules
      View existing inbound and outbound firewall rules via the Windows Defender Firewall console.
      PowerShell commands used for detailed listing.

    Block Telnet Port 23
      Created a new inbound rule blocking TCP traffic on port 23.
      Verified rule creation via GUI.

    Test Firewall Rule
      Tested connection to port 23 locally and remotely using telnet and PowerShell's "netstat -an | find ":23"".
      Confirmed blockage with failed connection attempts.
