## Intro
Checkout **``automation-api``** branch for code sample.

* The Automation API lets you embed Pulumi into applications and interfaces to empower others to get the infrastructure they need in the way you expect them to use it.

* The Automation API allows us to create an API for our current infrastructure. Having a basic set of commands that we can invoke programmatically via an interface is a nice touch, but it may not seem like much of an improvement. However, this kind of interface enables uses like a self-service web portal for others to provision infrastructure, a set of happy-path infrastructure that can all be deployed via chatbot or via other programs, or even as part of automated responses to an incident page. As engineers, we love to provision our stacks via a quick call, and we also like to make it easy for others to provision the same infrastructure with a simpler interface.

* Can be thought of as encapsulating the functionality of the CLI (**``pulumi up``**, **``pulumi preview``**, **``pulumi destroy``**, **``pulumi stack init``**, etc) but with more flexiblity. It is a strongly typed and safe way to use Pulumi in embedded contexts such as web servers without having to shell out to a CLI.

## Features:
### Strongly Typed
* The Automation API is strongly typed, which means that you can be confident that your code will worked as expected. This is in contrast to the Pulumi CLI, which is dynamically typed.

### Safe
* Because the Automation API uses a number of safeguards, such as type checking and validation, to prevent errors.

### Extensible
* Meaning that you can customize in to meet your specific needs. This can be done by adding new commands, plugins, and other features.

### Logging
* Pulumi has some built-in ability in the free tier to log with a call to **``pulumi.<log-level>``**. If you’re needing audit logging (tracking which system or who triggered each action), that’s on the Enterprise tier. We’re going to use the built-in logs, however, to get us going.

## Used for Variety of Purposes:
### CI/CD Integration
* Can be used to integrate Pulumi with your CI/CD pipeline. This allows you to automate the deployment of your infrastructure to production.

### Integration Testing
* Can be used to write integration tests for your Pulumi programs. This helps to ensure that your infrastructure is working as expected.

### Multi-stage Deployments
* Can be used to support multi-stage deployments, such as [blue-green](https://www.redhat.com/en/topics/devops/what-is-blue-green-deployment) deployments. This allows you to deploy new versions of your infrastructure without disrupting existing users.

### Deployments Involving Application Code
* Can be used to deploy infrastructure that is involved in the deployment of your application code. This can include things like database migrations and load balancers.

### Building Higher Level Tools
* Can be used to build higher level tools, such as custom CLIs over Pulumi. This can make it easier for developers to use Pulumi to manage their infrastructure.
