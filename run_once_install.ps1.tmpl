# Make sure it's a windows environment
{{ if ne .chezmoi.os "windows" -}}
exit
{{ end -}}

# install apps
$wingetPackages = @(
	"Microsoft.PowerToys",
	"Brave.Brave",
	"Microsoft.VisualStudioCode",
	"AmN.yasb",
	"glzr-io.glazewm",
	"KDE.KDEConnect"
)

foreach ($packageId in $wingetPackages) {
	$installedPackage = winget list --exact --id $packageId --accept-source-agreements 2>$null | Out-String
	if ($installedPackage -match "(?im)\b$([regex]::Escape($packageId))\b") {
		continue
	}

	winget install --exact --id $packageId --silent --accept-source-agreements --accept-package-agreements
	if ($LASTEXITCODE -ne 0) {
		throw "Could not install winget package $packageId."
	}
}

function Install-WslUbuntu {
	$wsl = Get-Command wsl.exe -ErrorAction SilentlyContinue
	if (-not $wsl) {
		throw "WSL is not available. Install the Windows Subsystem for Linux optional feature and reboot, then run chezmoi apply again."
	}

	$installedDistros = @(wsl.exe --list --quiet 2>$null | ForEach-Object { $_.Trim() } | Where-Object { $_ })
	$ubuntuDistro = $installedDistros | Where-Object { $_ -match '^Ubuntu(?:[-.]|$)' } | Select-Object -First 1
	if (-not $ubuntuDistro) {
		wsl.exe --install --distribution Ubuntu --no-launch
		if ($LASTEXITCODE -ne 0) {
			throw "Ubuntu installation failed. Windows may require a reboot before WSL can be installed."
		}
		$ubuntuDistro = "Ubuntu"
	}

	$ubuntu = Get-Command ubuntu.exe -ErrorAction SilentlyContinue
	if (-not $ubuntu) {
		throw "Ubuntu was installed but ubuntu.exe was not found. Reopen PowerShell and run chezmoi apply again."
	}

	$wslUser = $env:USERNAME
	if ($wslUser -notmatch '^[a-z_][a-z0-9_-]*$') {
		throw "The Windows username '$wslUser' cannot be used unchanged as an Ubuntu username. Use a lowercase name containing only letters, numbers, underscores, or hyphens."
	}

	$existingUser = wsl.exe --distribution $ubuntuDistro --user root -- id -u $wslUser 2>$null
	if ($LASTEXITCODE -ne 0) {
		# Initialize Ubuntu as root so the setup does not require interactive prompts.
		& $ubuntu.Source install --root 2>$null
		$createUser = 'username="$1"; if ! id -u "$username" >/dev/null 2>&1; then useradd --create-home --shell /bin/bash --groups sudo "$username"; passwd --lock "$username"; fi'
		wsl.exe --distribution $ubuntuDistro --user root -- bash -c $createUser -- $wslUser
	}
	if ($LASTEXITCODE -ne 0) {
		throw "Could not initialize Ubuntu or create the WSL user $wslUser."
	}

	& $ubuntu.Source config --default-user $wslUser
}

Install-WslUbuntu

function Resolve-InstalledExecutable {
	param(
		[string]$Name,
		[string[]]$SearchRoots
	)

	$command = Get-Command $Name -ErrorAction SilentlyContinue
	if ($command) {
		return $command.Source
	}

	foreach ($searchRoot in $SearchRoots) {
		if (Test-Path $searchRoot) {
			$executable = Get-ChildItem -Path $searchRoot -Filter $Name -File -Recurse -ErrorAction SilentlyContinue | Select-Object -First 1
			if ($executable) {
				return $executable.FullName
			}
		}
	}

	throw "Could not find $Name after installation."
}

function Register-ElevatedStartupTask {
	param(
		[string]$TaskName,
		[string]$ExecutablePath
	)

	$action = New-ScheduledTaskAction -Execute $ExecutablePath
	$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
	$principal = New-ScheduledTaskPrincipal -UserId "$env:USERDOMAIN\$env:USERNAME" -LogonType InteractiveToken -RunLevel Highest

	Unregister-ScheduledTask -TaskName $TaskName -Confirm:$false -ErrorAction SilentlyContinue
	Register-ScheduledTask -TaskName $TaskName -Action $action -Trigger $trigger -Principal $principal | Out-Null
}

$programFiles = [Environment]::GetFolderPath("ProgramFiles")
$localPrograms = Join-Path $env:LOCALAPPDATA "Programs"

$startupApps = @(
	@{
		TaskName = "Dotfiles - PowerToys"
		Executable = "PowerToys.exe"
		SearchRoots = @((Join-Path $programFiles "PowerToys"), $localPrograms)
	},
	@{
		TaskName = "Dotfiles - GlazeWM"
		Executable = "glazewm.exe"
		SearchRoots = @((Join-Path $programFiles "GlazeWM"), (Join-Path $localPrograms "GlazeWM"), $localPrograms)
	},
	@{
		TaskName = "Dotfiles - YASB"
		Executable = "yasb.exe"
		SearchRoots = @((Join-Path $programFiles "YASB"), (Join-Path $localPrograms "YASB"), $localPrograms)
	}
)

foreach ($startupApp in $startupApps) {
	$executablePath = Resolve-InstalledExecutable $startupApp.Executable $startupApp.SearchRoots
	Register-ElevatedStartupTask $startupApp.TaskName $executablePath
}
