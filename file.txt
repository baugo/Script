Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
Set-NetFirewallRule -DisplayGroup "File and Printer Sharing" -RemoteAddress 133.10.1.2
Enable-PSRemoting -Force -SkipNetworkProfileCheck
