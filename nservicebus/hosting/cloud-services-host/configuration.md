---
title: Configuration
summary: Configuring the endpoint when hosting in Azure Cloud Services
tags:
- Azure
- Cloud
- Configuration
---

## Enabling the Transport

When using one of the NServiceBus provided hosting processes, the `UseTransport<T>` should be called on the endpoint configuration. For example using Azure Service Bus Transport

snippet:AzureServiceBusTransportWithAzureHost


Example using azure storage queues transport:

snippet:AzureStorageQueueTransportWithAzureHost


## Enabling the Persistence

The Azure Storage Persistence can be enabled by specifying the `UsePersistence<AzureStoragePersistence>` on the endpoint config.

snippet:PersistenceWithAzureHost

NOTE: In Version 4, when hosting in the Azure role entrypoint provided by `NServiceBus.Hosting.Azure`, these persistence strategies will be enabled by default.

## Configuring for cloud service hosting

For a detailed description of the cloud service configuration in Azure, see [What is the Cloud Service model and how do I package it?](https://azure.microsoft.com/en-us/documentation/articles/cloud-services-model-and-package/).

To configure NServiceBus to connect to a specific Azure storage account (for Azure Queues) or a Azure Service Bus namespace, one must set the [appropriate connection string for each option](http://www.connectionstrings.com/windows-azure/).

## Configuration override convention

Because Azure cloud services has it's own configuration model, but NServiceBus is typically used with it's configuration in app.config, a convention based override model is used. Where most of the configuration is in app.config, but any setting can be added 'by convention' to the service configuration file to override the original value in app.config. This makes it easy to develop locally (without the service runtime), but still make use of this feature in production.

NServiceBus makes extensive use of the .NET configuration section model, which allows it to apply default settings if specified anything in `app.config`. If nothing is specified then the following will apply:

```
public class AzureSubscriptionStorageConfig : ConfigurationSection
{
    [ConfigurationProperty("ConnectionString", IsRequired = false, DefaultValue = "UseDevelopmentStorage=true")]
    public string ConnectionString
    {
        get
        {
            return this["ConnectionString"] as string;
        }
        set
        {
            this["ConnectionString"] = value;
        }
    }
}
```

This setting can be overridden in the app.config file, by specifying this config section:

```
<configSections>
	<section name="AzureSubscriptionStorageConfig" type="NServiceBus.Config.AzureSubscriptionStorageConfig, NServiceBus.Hosting.Azure" />
</configSections>
<AzureSubscriptionStorageConfig ConnectionString="YourConnectionstring" />
```

When hosting in a Azure cloud service this setting can be overridden in the service configuration (`.cscfg`) file.

First define the setting in the service definition file (`.csdef`) and then specify the value for every cloud service deployment in the Cloud Services project.

`.csdef`

	<WorkerRole name="VideoStore.Sales">
	   <ConfigurationSettings>
	      <Setting name="AzureSubscriptionStorageConfig.ConnectionString"/>
	   </ConfigurationSettings>
	</WorkerRole>

The name to be used for the property override is always structured like this: `TagName.PropertyName`. If tags were nested it's a repetition of the pattern `ParentTagName.ChildTagName.PropertyName`. It's currently impossible to override parent tags that would contain multiple of the same child tag, therefore it's impossible to override `MessageEndpointMappings` in this way.

`.cscfg`

	<Role name="VideoStore.Sales">
	    <Instances count="2" />
	    <ConfigurationSettings>
	         <Setting name="AzureSubscriptionStorageConfig.ConnectionString" value="YourConnectionString"/>
	    </ConfigurationSettings>
	</Role>

The override order used in this example applies, lowest priority is the default value, then the app.config value is applied, and than the service configuration value is applied.


### Azure Storage Queues

In the Azure Service Configuration file (ServiceConfiguration.cscfg), add the following sections:

```
<?xml version="1.0" encoding="utf-8"?>
<ServiceConfiguration serviceName="AzureService"
xmlns="http://schemas.microsoft.com/ServiceHosting/2008/10/ServiceConfiguration"
schemaVersion="2013-03.2.0">
  <Role name="{role name}">
    <Instances count="1" />
    <ConfigurationSettings>
      <Setting name="AzureQueueConfig.ConnectionString"
      value="DefaultEndpointsProtocol=https;AccountName={the account name here};
      AccountKey={the account key here}" />
      <Setting name="AzureQueueConfig.QueueName" value="{the queue name here}" />
...
    </ConfigurationSettings>
  </Role>
</ServiceConfiguration>
```

The "AzureQueueConfig.ConnectionString" for Azure Queues follows this format:

    DefaultEndpointsProtocol=https;AccountName=myAccount;AccountKey=myKey;QueueEndpoint=customEndpoint;

Alternatively, use the Azure development environment emulator by using this connection string:

    UseDevelopmentStorage=True;

In the NServiceBus solution, specify the Endpoint Configuration to use AzureStorageQueue transport:

```
public class EndpointConfig : IConfigureThisEndpoint, AsA_Worker
{
    public void Customize(BusConfiguration builder)
    {
        builder.UseTransport<AzureStorageQueueTransport>();
    }
}
```

### Azure Service Bus

In the Azure Service Configuration file
(ServiceConfiguration.cscfg), add the following sections:

```
<?xml version="1.0" encoding="utf-8"?>
<ServiceConfiguration serviceName="AzureService"
xmlns="http://schemas.microsoft.com/ServiceHosting/2008/10/ServiceConfiguration"
schemaVersion="2013-03.2.0">
  <Role name="{role name}">
    <Instances count="1" />
    <ConfigurationSettings>
      <Setting name="AzureServiceBusQueueConfig.ConnectionString"
      value="Endpoint=sb://{namespace here}.servicebus.windows.net/;
      SharedAccessKeyName=RootManageSharedAccessKey;
      SharedAccessKey={shared access key here}" />
...
    </ConfigurationSettings>
  </Role>
</ServiceConfiguration>
```


The "AzureServiceBusQueueConfig.ConnectionString" for Azure Service Bus namespace connection string can be retrieved from the Azure portal using an authorized account.

In the NServiceBus solution, specify the endpoint configuration to use AzureServiceBus transport:

```
public class EndpointConfig : IConfigureThisEndpoint, AsA_Worker
{
    public void Customize(BusConfiguration builder)
    {
        builder.UseTransport<AzureServiceBusTransport>();
    }
}
```