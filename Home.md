1. <a href="#purpose">What's the purpose of the Config Validator?</a>
1. <a href="#files">What kind of files does this project validate?</a>
1. <a href="#validations">What kind of validation does it perform?</a>
1. <a href="#user-validations">Can I add my own validations?</a>
1. <a href="#setup">What are the steps to setup my config repo?</a>
1. <a href="#run-local">Can I run the scripts locally?</a>

> **Instructions**
> - If you have general questions regarding validation of config repo files, read on.
> - If you want to jump ahead on the technical details, go to the sidebar with the topics in the order presented.

<a name="purpose"></a>
## What's the purpose of the Config Validator?

> **Requirement**
> Make sure you understand the [purpose of the config server](https://github.intuit.com/servicesplatform-tools/spring-cloud-config-reference-service/wiki) and how it helps you manage service configuration stored in Github repos.

The Spring Cloud Config Validator, aka `Config Validator`, can be used to **automagically** validate changes in configuration files from a Spring Cloud Config repo. That is, when changing files with extensions `.json`, `.yml` or `.yaml`, or `.properties`, Intuit's Github Enterprise can statically validate those files on your behalf and, as a result of a failure, block commits from being merged on the `Intuit.com` origin.

This project is an optional helper service that can help you and your team increase the quality of the changes made to configuration files. In fact, it will definitely help you during any phase from development to production.

Go to section [Setup Config Repo Hook](Setup-Config-Repo-Pre-receive-Hook) if you already know about it and is ready to setup your repo.

<a name="files"></a>
## What kind of files does this project validate?

This project will validate the extension files supported by the Spring Cloud Config Server, namely with extensions `.json`, `.yml` or `.yaml`, or `.properties`.

<a name="validations"></a>
## What kind of validation does it perform?

At this first implementation, this script will only perform `static` validation based on the file extension.

* `.json` files are validated using the regular `.json` parser https://docs.python.org/3/library/json.html.
* `.yml` or `.yaml` files are validated using a regular `.yml` parser http://pyyaml.org/wiki/PyYAML.
* `.properties` files are validated using a Java Properties parser https://pypi.python.org/pypi/pyjavaproperties.

Future releases will implement more validations.

<a name="user-validations"></a>
## Can I add my own validations?

Version `v1.0.0` only supports static validation base on file extension as described above. We have plans to perform the following:

* Users define configuration validations in the level of properties.
 * Variable Types
 * Variable Type Ranges
 * Others at your request.

Please contact the team on the links below for requirements.

<a name="setup"></a>
## What are the steps to setup my config repo?

Make sure you already have [setup a config repo with properties](https://github.intuit.com/servicesplatform-tools/spring-cloud-config-reference-service/wiki/Config-Properties-Setup). Then, you can go to the section [Setup Config Repo Hook](Setup-Config-Repo-Pre-receive-Hook) for details.

<a name="run-local"></a>
## Can I run the scripts locally?

Yes, you can! Before you do so, make sure you have either Python or Docker to execute the validation locally.
