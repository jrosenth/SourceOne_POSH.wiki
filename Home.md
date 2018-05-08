# What is the SourceOne PowerShell ?

The SourceOne PowerShell module provides a means of scripting and automating SourceOne configuration and management functions without using the SourceOne console application.  Until now the EMC SourceOne console (MMC) has been the only way of configuring and managing a SourceOne installation.

This PowerShell module provides wrappers around many of the same .NET and COM objects used by the EMC SourceOne MMC.

Why have a SourceOne Powershell module ?
========================================
EMC SourceOne lacks an open and well documented management API.  Most modern enterprise software today provides some means of managing it through a well documented, usually RESTful, API.

Microsoft Windows PowerShell has become the "de facto" standard for automating and integrating the administration of Windows based software components in Windows environments.  SourceOne being a primarily Windows based application, publishes and uses COM and .NET objects and interfaces for its management.  Accessing .NET objects and interfaces from PowerShell is relatively easy and therefore using PowerShell to automate SourceOne administration is a natural progression.

The genesis of the "SourceOne PowerShell" was to pull together scripts and common functions that had been "figured out" over a period of time, into a single package, a PowerShell module or modules.  

This module should become a vehicle for creating and distributing building blocks of reusable and common functions.   Further it can become a platform for automating common administrative functions which until now were only accessible through the SourceOne administration console (MMC).

  

Naming Conventions
============================================
 * "Show-" commands produce nicely formatted data which can be redirected to a file.  These can be thought of as reporting commands.  The output from "Show-" command cannot easily be used for further processing or analysis.
 * "Get-" commands produce or return PowerShell objects, arrays of objects, or lists of objects.  The returned objects(s) from any "Get-" command can be further processed or manipulated using other PowerShell language constructs and pipelining.


Available Commands
========================================
One of the foundation concepts in Windows PowerShell is that you should only need to learn a single set of skills and behaviors for any given task; if you've already learned to use the Get-Help command to obtain instructions for a native cmdlet, you can use Get-Help to obtain instructions for SourceOne cmdlets.

To find out what SourceOne cmdlets and functions are available, a convenience command "Get-ES1Commands" has been created.  Executing this cmdlet will display a list of all the public cmdlets and functions available in the SourceOne PowerShell module.

If you wanted to "get-help" on all cmdlets and functions contained within the "SourceOne_POSH" module you can use the command:
```powershell
   Get-Command -module SourceOne_POSH | Get-Help -detail
```
