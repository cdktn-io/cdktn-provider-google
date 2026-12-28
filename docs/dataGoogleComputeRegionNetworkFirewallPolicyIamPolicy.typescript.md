# `dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy` Submodule <a name="`dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy` Submodule" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy <a name="DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy | google_compute_region_network_firewall_policy_iam_policy}.

#### Initializers <a name="Initializers" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

new dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy(scope: Construct, id: string, config: DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig">DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig">DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toHclTerraform">toHclTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.instanceFqn">instanceFqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetProject">resetProject</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetRegion">resetRegion</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `resetId` <a name="resetId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetId"></a>

```typescript
public resetId(): void
```

##### `resetProject` <a name="resetProject" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetProject"></a>

```typescript
public resetProject(): void
```

##### `resetRegion` <a name="resetRegion" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.resetRegion"></a>

```typescript
public resetRegion(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformDataSource">isTerraformDataSource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isConstruct"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isConstruct(x: any)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformElement"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformDataSource` <a name="isTerraformDataSource" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformDataSource"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformDataSource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.isTerraformDataSource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy that should be imported.

Refer to the {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.etag">etag</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.policyData">policyData</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.projectInput">projectInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.regionInput">regionInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.project">project</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.region">region</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `etag`<sup>Required</sup> <a name="etag" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.etag"></a>

```typescript
public readonly etag: string;
```

- *Type:* string

---

##### `policyData`<sup>Required</sup> <a name="policyData" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.policyData"></a>

```typescript
public readonly policyData: string;
```

- *Type:* string

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `projectInput`<sup>Optional</sup> <a name="projectInput" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.projectInput"></a>

```typescript
public readonly projectInput: string;
```

- *Type:* string

---

##### `regionInput`<sup>Optional</sup> <a name="regionInput" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.regionInput"></a>

```typescript
public readonly regionInput: string;
```

- *Type:* string

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `project`<sup>Required</sup> <a name="project" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.project"></a>

```typescript
public readonly project: string;
```

- *Type:* string

---

##### `region`<sup>Required</sup> <a name="region" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.region"></a>

```typescript
public readonly region: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig <a name="DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.Initializer"></a>

```typescript
import { dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy } from '@cdktn/provider-google'

const dataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig: dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.name">name</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#name \| DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#name}. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#id \| DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#id}. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.project">project</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#project \| DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#project}. |
| <code><a href="#@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.region">region</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#region \| DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#region}. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#name | DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#name}.

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#id | DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `project`<sup>Optional</sup> <a name="project" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.project"></a>

```typescript
public readonly project: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#project | DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#project}.

---

##### `region`<sup>Optional</sup> <a name="region" id="@cdktn/provider-google.dataGoogleComputeRegionNetworkFirewallPolicyIamPolicy.DataGoogleComputeRegionNetworkFirewallPolicyIamPolicyConfig.property.region"></a>

```typescript
public readonly region: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/google/8.12.0/docs/data-sources/compute_region_network_firewall_policy_iam_policy#region | DataGoogleComputeRegionNetworkFirewallPolicyIamPolicy#region}.

---



