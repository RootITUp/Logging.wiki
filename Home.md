# Powershell Logging Module

## Concepts

* [[Features|Features]]
* [[Installation|Installation]]
* [[Usage|Usage]]

## Targets

* [[About Targets|Targets]]
* [[Console|Console]]
* [[Email|Email]]
* [[File|File]]
* [[ElasticSearch|ElasticSearch]]
* [[Seq|Seq]]
* [[Slack|Slack]]
* [[Teams|Teams]]
* [[WinEventLog|WinEventLog]]

## Commands

* [[Add‐LoggingLevel|Add‐LoggingLevel]]
* [[Add‐LoggingTarget|Add‐LoggingTarget]]
* [[Get‐LoggingAvailableTarget|Get‐LoggingAvailableTarget]]
* [[Get‐LoggingCallerScope|Get‐LoggingCallerScope]]
* [[Get‐LoggingDefaultFormat|Get‐LoggingDefaultFormat]]
* [[Get‐LoggingDefaultLevel|Get‐LoggingDefaultLevel]]
* [[Get‐LoggingTarget|Get‐LoggingTarget]]
* [[Get‐LoggingTargetAvailable|Get‐LoggingTargetAvailable]]
* [[Set‐LoggingCallerScope|Set‐LoggingCallerScope]]
* [[Set‐LoggingCustomTarget|Set‐LoggingCustomTarget]]
* [[Set‐LoggingDefaultFormat|Set‐LoggingDefaultFormat]]
* [[Set‐LoggingDefaultLevel|Set‐LoggingDefaultLevel]]
* [[Wait‐Logging|Wait‐Logging]]
* [[Write‐Log|Write‐Log]]

## TL;DR

```powershell
Set-LoggingDefaultLevel -Level 'WARNING'
Add-LoggingTarget -Name Console
Add-LoggingTarget -Name File -Configuration @{Path = 'C:\Temp\example_%{+%Y%m%d}.log'}

$Level = 'DEBUG', 'INFO', 'WARNING', 'ERROR'
foreach ($i in 1..100) {
    Write-Log -Level ($Level | Get-Random) -Message 'Message n. {0}' -Arguments $i
    Start-Sleep -Milliseconds (Get-Random -Min 100 -Max 1000)
}

Wait-Logging # See Note
```

### NOTE

When used in *unattended* scripts (scheduled tasks, spawned process) you need to call Wait-Logging to avoid losing messages. If you run your main script in an interactive shell that stays open at the end of the execution you could avoid using it (keep in mind that if there are messeages in the queue when you close the shell, you'll lose it)
