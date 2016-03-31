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
  * Include other parameters as needed. Users can hit these parameters using WithOptions, which splats valid parameters against your deployment script

Continuing with the SCP example, I would create \\Path\To\PSDeploy\PSDeployScripts\SCP.ps1

Here's how you might use the Deployment parameter:

```powershell
param(
    [ValidateScript({ $_.PSObject.TypeNames[0] -eq 'PSDeploy.Deployment' })]
    [psobject[]]$Deployment
    #... other params
)

foreach($Deploy in $Deployment)
{
    Do-SomethingWith $Deploy.DeploymentName
    Do-SomethingElseWith $Deploy.Source
    foreach($Target in $Deploy.Targets)
    {
        Deliver-SomethingTo $Target -From $Deploy.Source
    }
}
```

If you need to pass through your parameters to another function, you can simply remove the Deployment key from PSBoundParameters and splat as needed:

```
# $Deployment would still be available, just not listed in bound params.
$PSBoundParameters.Remove('Deployment')
```

See [PSDeployScripts](https://github.com/RamblingCookieMonster/PSDeploy/blob/master/PSDeploy/PSDeployScripts) for several examples

## Viewing the Environment State in a DeploymentScript

You can absolutely write your own debug or verbose output to handle this, but if you want a quick and dirty view into the environment of a DeploymentScript, you can invoke a deployment using the noop DeploymentType.  This simply spits back the deployments, bound parameters, session variables, and environment variables seen within the deployment script.

Here's a quick example:

```powershell
Deploy SomeDeploymentName {
    By noop {
        if($Explorer = Get-Item C:\Windows\explorer.exe)
        {
            FromSource MyModule
            To C:\PSDeployTo
            WithOptions @{
                Mirror = $True
                Environment = $Environment
                StringParameter = $Explorer
            }
        }
    }
}
```

.....
