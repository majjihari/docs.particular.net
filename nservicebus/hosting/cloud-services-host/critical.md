---
title: Critical Error Behavior
summary: Handling Critical errors in Azure Cloud Services
tags:
 - Hosting
 - Worker Roles
 - Web Roles
 - Azure
 - Cloud
 - Critical Errors
---

## Handling critical errors


### Azure Host Versions 6.2.2 and above

Azure host is terminated on critical errors by default. When host is terminated, Azure Fabric will restart the host automatically.


### Azure Host Versions 6.2.1 and below

Azure host is not terminated on critical errors by default and only shuts down the bus. This would cause role not to process messages until host (role) is restarted. To address this, implement critical errors handling code that shuts down the host.

snippet:DefineCriticalErrorActionForAzureHost