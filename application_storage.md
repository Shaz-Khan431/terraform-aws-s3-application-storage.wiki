# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "application_storage" {
  source = "git::https://github.com/Shaz-Khan431/terraform-aws-s3-application-storage.git?ref=application_storage/v0.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| terraform | >= 1.5.0 |
| aws | >= 6.37 |

## Providers

| Name | Version |
|------|---------|
| aws | >= 6.37 |

## Resources

| Name | Type |
|------|------|
| [aws_s3_bucket.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | resource |
| [aws_s3_bucket_lifecycle_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) | resource |
| [aws_s3_bucket_logging.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_logging) | resource |
| [aws_s3_bucket_ownership_controls.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_ownership_controls) | resource |
| [aws_s3_bucket_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy) | resource |
| [aws_s3_bucket_public_access_block.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_public_access_block) | resource |
| [aws_s3_bucket_server_side_encryption_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_server_side_encryption_configuration) | resource |
| [aws_s3_bucket_versioning.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_versioning) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_partition.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/partition) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| application | Name of the application that owns the bucket, like claims. First segment of the bucket name. | `string` | n/a | yes |
| data\_classification | Sensitivity of the data in the bucket. Only options are phi, confidential, or internal. | `string` | n/a | yes |
| environment | Environment the bucket belongs to. Only options are dev / qa / uat / prod. | `string` | n/a | yes |
| purpose | What the bucket holds, like exports. Lets one application own several buckets per environment. | `string` | n/a | yes |
| access\_log\_bucket | Name of an existing bucket to receive S3 server access logs. Must be in the same account and region, use SSE-S3 encryption, and allow the S3 logging service to write to it. Null disables access logging. | `string` | `null` | no |
| additional\_policy\_json | Bucket policy JSON document whose statements are added after the module's baseline statements, e.g. built with jsonencode(). Statement must be a list. | `string` | `null` | no |
| kms\_key\_arn | ARN of an existing customer managed KMS key for default encryption. Null uses SSE-S3 (AES256). Callers writing or reading objects need kms:GenerateDataKey and kms:Decrypt on the key. | `string` | `null` | no |
| noncurrent\_version\_expiration\_days | Days to keep a previous object version before it is permanently deleted. Also applies after versioning is turned off, so versions kept from before still expire. | `number` | `90` | no |
| tags | Additional tags for the bucket. The module's standard tags (Application, Environment, Purpose, DataClassification, ManagedBy, Module) take precedence on conflicting keys. | `map(string)` | `{}` | no |
| versioning\_enabled | Keep previous versions of objects when they are overwritten or deleted. Setting this to false on a bucket that was already versioned suspends versioning; S3 keeps existing versions until they expire. | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| bucket\_arn | ARN of the bucket, for IAM policies granting access. Known at plan time. |
| bucket\_name | Name of the bucket, for application configuration and SDK/CLI calls. |
| bucket\_regional\_domain\_name | Regional domain name of the bucket. Can be used for things like CloudFront origins or region-specific endpoints. |
| encryption\_algorithm | Default encryption applied to objects: AES256 (SSE-S3) or aws:kms (SSE-KMS). With aws:kms, callers also need kms:GenerateDataKey and kms:Decrypt on the key. |
| tags | Tags applied to the bucket, including the module's standard tags. |
| versioning\_status | Versioning state of the bucket: Enabled or Suspended. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2026-09-28)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/Shaz-Khan431/terraform-aws-s3-application-storage/pull/1)** - docs: add readme and design notes

<!-- techpivot/terraform-module-releaser:release-pr:1:Shaz-Khan431/terraform-aws-s3-application-storage#1 -->