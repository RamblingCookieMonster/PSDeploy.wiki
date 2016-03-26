PSDeploy is somewhat extensible. There are two quick steps to add your own deployment:

* Update PSDeploy.yml to tell PSDeploy about your new DeploymentType, and the script that it uses
* Create the script that your DeploymentType runs

## Updating PSDeploy.yml

PSDeploy.yml can be found in the root of the PSDeploy module folder. Edit this to add a new DeploymentType.

  * The DeploymentType name is the root node
  * The script node defines what script to run for these deployment types (This looks in PSDeploy\PSDeployScripts\)
  * The description is displayed for users when they run Get-PSDeploymentType

For example, I might add support for SCP:

```yaml
SCP:
  Script: SCP.ps1
  Description: Deploys artifacts using SCP. Requires Posh-SSH
```

## Writing a Deployment Script

Now that PSDeploy knows the name of your DeploymentType, and the path to a script it will run, we need to actually write the script!

* Create the associated script in PSDeploy\PSDeployScripts
  * Include a 'Deployment' parameter.

Continuing with the SCP example, I would create \\Path\To\PSDeploy\PSDeployScripts\SCP.ps1

Here's how I use the Deployment parameter:

```powershell
param(
    [ValidateScript({ $_.PSObject.TypeNames[0] -eq 'PSDeploy.Deployment' })]
    [psobject[]]$Deployment
    #... other params
)

# Further down, I could remove deployment From PSBoundParameters, and splat PSBoundParameters as needed.
# $Deployment would still be available, just not listed in bound params.
$PSBoundParameters.Remove('Deployment')
```

See [\\\\Path\To\PSDeploy\PSDeployScripts\Filesystem.ps1](https://github.com/RamblingCookieMonster/PSDeploy/blob/master/PSDeploy/PSDeployScripts/FileSystem.ps1) for an example

## Optional: Update the yml schema as needed

Get-PSDeployment processes the yaml into a number of 'Deployment' objects.

If you need other data included, you can extend the YML and reference the 'Raw' property on the deployment objects: this contains the raw converted YAML. Ideally, you can use the Options node, rather than arbitrarily modifying the schema.