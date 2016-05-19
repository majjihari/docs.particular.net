---
title: Logging
summary: Setting up logging in Azure Cloud Services.
tags:
 - Worker Roles
 - Web Roles
 - Azure
 - Cloud
 - Logging
---

## Logging

The NServiceBus [logging](/nservicebus/logging/) integrates with the Azure Diagnostics service through a simple trace logger. In the past it would itself setup Azure diagnostics service and integrate with it directly, but this is no longer the case today. The primary reason for this is that Visual Studio tooling now sets up everything.

If the following trace listener is added to the `app.config`, all NServiceBus logs will be forwarded to the diagnostics service.

```
<system.diagnostics>
	<trace>
	<listeners>
		<add 
			type="Microsoft.WindowsAzure.Diagnostics.DiagnosticMonitorTraceListener, Microsoft.WindowsAzure.Diagnostics, Version=2.2.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35"
			name="AzureDiagnostics">
			<filter type="" />
		</add>
	</listeners>
	</trace>
</system.diagnostics>
```

Logging settings can than be controlled by configuring the Azure diagnostics service itself using a `.wadcfg` file. Check out the [MSDN documentation](https://msdn.microsoft.com/library/azure/hh411551.aspx) for more information on this topic.