<html>
<body>
<!--StartFragment--><h1><code>Select-VMForDecom.ps1</code> – Interactive VM Decommissioning Selector</h1><h2>🧭 Purpose</h2><p><span>Facilitates safe and accurate virtual machine decommissioning by:</span></p><ul><li><p><span>Listing all VMs matching a name (partial or full)</span></p></li><li><p><span>Displaying their folder hierarchy</span></p></li><li><p><span>Prompting the user to confirm and select the intended VM</span></p></li></ul><div></div><h2>✅ Prerequisites</h2><ul><li><p><span>PowerCLI installed and imported</span></p></li><li><p><span>Connection to a vCenter environment</span></p></li><li><p><span>Sufficient permissions to view and decommission VMs</span></p></li></ul><div></div><h2>🛠 Parameters</h2><div><div>
Parameter | Required | Description
-- | -- | --
VMName | Yes | The name (partial or full) of the VM to search
TenantFolder | No | Optional expected folder path used for validation or auditing

</div></div><!--EndFragment-->
</body>
</html>