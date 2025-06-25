<html>
<body>
<!--StartFragment--><h1><code>Start-ADDecom.ps1</code> – Active Directory Decommission Prep</h1><h2>🧭 Purpose</h2><p><span>Prepares an Active Directory computer object for decommissioning by:</span></p><ul><li><p><span>Exporting key metadata</span></p></li><li><p><span>Disabling the account</span></p></li><li><p><span>Moving it to a staging OU</span></p></li><li><p><span>Tagging it for tracking</span></p></li><li><p><span>Logging the entire process</span></p></li></ul><div></div><h2>✅ Prerequisites</h2><ul><li><p><span>PowerShell running as administrator</span></p></li><li><p><span><code>ActiveDirectory</code> PowerShell module installed</span></p></li><li><p><span>Domain credentials with permissions to manage computer objects and move AD entries</span></p></li></ul><div></div><h2>🛠 Parameters</h2><div><div>
Parameter | Required | Description
-- | -- | --
ComputerName | Yes | Name of the AD computer to decommission
TicketNumber | Yes | Reference number or ticket ID used for audit tracking
ExportPath | No | Optional custom path to save JSON export (defaults to current folder)

</div><div></div></div><div></div><!--EndFragment-->
</body>
</html>