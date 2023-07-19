Checkout **``abs_enc``** branch for code example.

# Intro to Component Resource
* is a logical grouping of resources.
* A resource in Pulumi terms is basically a building block.
* That building block could be a base component like an **``s3.Bucket``** object that’s managed by external providers like your favorite cloud provider.
* Alternatively, a resource could be a group of other resources that implements abstraction and encapsulation for reasons like defining a common pattern. This latter type of resource is called a Component Resource in Pulumi’s terminology.

## Creating a Component Resource
* Create a subclass of **``ComponentResource``**.
* Inside of its constructor, chain to the base constructor, passing its type string, name, arguments, and options.
* Also inside of its constructor, allocate any **``child``** resources, passing the **``parent``** option as appropriate to ensure component resource children are parented correctly.
* Here's an example:
```
class FooComponent(pulumi.ComponentResource):
    def __init__(self, name, opts=None):
        super().__init__('pkg:index:FooComponent', name, None, opts)
```
* Upon creating a new instance of **``FooComponent``** the call to the constructor registers the component resource instance with the Pulumi engine.
* all resources must have a name, a component resource constructor should accept a name and pass it to super.
## Dynamic Providers
* full control over one of the custom resource’s lifecycle in your component resource
* including running specific code when a resource has been updated or deleted

## Register a Resource
* A component resource must register a unique type name with the base constructor.
* In our example **``pkg:index:FooComponent``**
* This is to reduce the potential of other type name conflicts, this name contains the package and module name, in addition to the type: **``<package>:<module>:<type>``**. These name are namespaced alongside non-component resources, such as **``aws:lambda:Function``**

## Creating Child Resources
* Component resources often contain child resources.
* The names of child resources are often derived from the component resources’s name to ensure uniqueness. For example, you might use the component resource’s name as a prefix.
* Child resources must be registered
This example demonstrates both the naming convention and how to designate the component resource as the parent:
```
bucket = s3.Bucket(f"{name}-bucket", opts=pulumi.ResourceOptions(parent=self))
```
## Registering Component Outputs
* Define output properties by using register_outputs.
* The Pulumi engine uses this information to display the logical outputs of the component resource and any changes to those outputs will be shown during an update.
* For example, this code registers an S3 bucket's name:
```
self.register_outputs({
    'bucket_name': self.bucket.bucket_name
})
```
* The call to **``registerOutputs``** typically happens at the very end of the component resource’s constructor.

## Inheriting Resource Providers
* One option all resources have is the ability to pass an explicit resource provider to supply explicit configuration settings.
* For instance, you may want to ensure that all AWS resources are created in a different region than the globally configured region.
* In the case of component resources, the challenge is that these providers must flow from parent to children.
* The providers option allows us to pass a value that contains a map from provider name to the explicit provider instance to be used by the component resource.
* This example overrides the globally configured AWS region and sets it to us-east-1. Note that **``myk8s``** is the name of Kubernetes provider:
```
bucket1 = FooComponent('test-bucket-1', 'default', pulumi.ResourceOptions(
    providers={
        'aws': useast1,
        'kubernetes': myk8s
    })
)

```