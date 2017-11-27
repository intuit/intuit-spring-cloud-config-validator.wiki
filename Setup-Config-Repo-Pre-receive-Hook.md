## Contents

1. <a href="#githib-pre-receive-hooks">Github Pre-receive Hooks</a>
1. <a href="#enable-pre-receive-hook">Enable Pre-receive Hook</a>
1. <a href="#disable-pre-receive-hook">Disable Pre-receive Hook</a>

<a name="github-pre-receive-hooks"></a>
## Github Pre-receive Hooks

> **Information**
> - If you have onboarded to the Intuit's Configuration Service, this `pre-receive` hook is enabled automatically.
> - Pre-receive hooks are fully documented at https://help.github.com/enterprise/2.8/admin/guides/developer-workflow/about-pre-receive-hooks/

The `Spring Cloud Config Validator` project exposes its script as a Pre-receive hook in Github Enterprise, which is fully compatible with the Intuit's Github Host. The Validator script will validate configuration changes in the following scenarios:

Scenario                 | Expected Behavior
------------------------ | ---
Validate Local`git push` | When the user executes `git push origin REPO` and the origin is a valid Intuit's Github Enterprise URL.
Validate Online commits  | When updating any Config Server configuration file through the Intuit's Github Enterprise UI.
Validate Pull Requests   | When pressing the button `Merge Pull Request` when accepting a Pull Request.

Enabling or disabling the hook is enabled.

<a name="enable-pre-receive-hook"></a>
## Enable Pre-receive Hook

> **Note**
> You can enable the pre-receive hook any time in your repository. That won't cause any repo access disruption.

Go to <i class="icon-cog"></i> **Settings -> Hooks and services -> Pre-receive hooks** section and enable the `Spring Cloud Config Validator`. Then, make sure it is **Enabled** instead of **Disabled** as shown below. You will see a green bullet prefixing the name.

[[images/enabled-spring-cloud-config-validator.png]]

<a name="disable-pre-receive-hook"></a>
## Disable Pre-receive Hook

> **Note**
> You can disable the pre-receive hook at any moment and it won't cause any repository disruption. 

Opposite to the previous section, you must make sure it is **Disabled** as shown in the other hooks in the previous example. You will see a gray bullet prefixing the name.
