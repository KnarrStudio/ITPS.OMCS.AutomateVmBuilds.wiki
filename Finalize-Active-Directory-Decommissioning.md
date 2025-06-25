<html>
<body>
<!--StartFragment--><h1><code>Finish-ADDecom.ps1</code> – Finalize Active Directory Decommissioning</h1><h2>🧭 Purpose</h2><p><span>Completes the AD computer decommissioning process by:</span></p><ul><li><p><span>Verifying decommission tags</span></p></li><li><p><span>Exporting a final AD record (optional)</span></p></li><li><p><span>Removing the object from Active Directory</span></p></li><li><p><span>Logging each step to the console</span></p></li></ul><div></div><h2>✅ Prerequisites</h2><ul><li><p><span>PowerShell with administrative privileges</span></p></li><li><p><span><code>ActiveDirectory</code> module installed</span></p></li><li><p><span>Permissions to read and delete computer accounts in AD</span></p></li></ul><div></div><h2>🛠 Parameters</h2><div><div>
Parameter | Required | Description
-- | -- | --
ComputerName | Yes | Name of the AD computer object to be validated and removed
TicketNumber | Yes | Decommissioning reference number or ticket ID
DecomDate | No | Optional tag date for filtering (defaults to current date yyyy-MM-dd)

</div><div></div></div><div></div><!--EndFragment-->
</body>
</html>