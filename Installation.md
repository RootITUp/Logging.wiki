### PowerShell Gallery

```powershell
> Install-Module Logging
> Import-Module Logging
```

### GitHub

#### Clone Repo

```terminal
> git clone https://github.com/EsOsO/Logging.git
> Import-Module .\Logging\Logging.psm1

```

#### Download Repo

* Download [the zip](https://github.com/EsOsO/Logging/releases/latest)
* Ublock the zip file (`Unblock-File -Path <path_to_zip>`)
* Unzip the content of "Logging-master" to:
  * C:\Program Files\WindowsPowerShell\Modules\Logging **[System wide]**
  * D:\Users\\{username}\Documents\WindowsPowerShell\Modules\Logging **[User only]**

```powershell
> Import-Module Logging
```
