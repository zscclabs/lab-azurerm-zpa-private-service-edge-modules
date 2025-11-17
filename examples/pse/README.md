# Zscaler Private Access (ZPA) Private Service Edge - Azure Deployment Example

This example demonstrates how to deploy ZPA Private Service Edge (PSE) infrastructure in Azure.

## SSH Key Configuration

This Terraform configuration supports two methods for SSH key management:

### Option 1: Auto-Generated SSH Keys (Default)

By default, Terraform will automatically generate a new SSH key pair using the `tls_private_key` resource. The private key will be saved locally as a PEM file.

**Note:** This approach is suitable for POC/testing environments but is **not recommended for production deployments**.

To use auto-generated keys, simply leave the `ssh_public_key_file` variable empty (default behavior):

```hcl
# In terraform.tfvars - no need to set this variable
# ssh_public_key_file = ""
```

The generated private key will be saved as: `./<name_prefix>-key-<random_suffix>.pem`

### Option 2: Use Existing SSH Public Key (Recommended for Production)

For production deployments, you can specify an existing SSH public key file. This key will be used for all PSE VMs and Bastion hosts (if deployed).

**To use an existing SSH public key:**

1. Ensure you have an SSH public key file (e.g., `~/.ssh/id_rsa.pub`)

2. Set the `ssh_public_key_file` variable in your `terraform.tfvars`:

```hcl
# terraform.tfvars
ssh_public_key_file = "~/.ssh/id_rsa.pub"

# Or use an absolute path
ssh_public_key_file = "/Users/yourusername/.ssh/id_rsa.pub"

# Or use a custom key
ssh_public_key_file = "/path/to/your/custom_key.pub"
```

3. Run Terraform as usual:

```bash
terraform init
terraform plan
terraform apply
```

**Benefits of using an existing SSH key:**
- More secure than auto-generated keys
- Private key never stored in Terraform state
- Use your existing key management practices
- Same key can be used across multiple deployments
- Easier to manage and rotate keys

### SSH Key Format

The SSH public key should be in OpenSSH format (typically starts with `ssh-rsa`, `ssh-ed25519`, etc.). Example:

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC... user@hostname
```

### Variables Reference

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `ssh_public_key_file` | Path to an existing SSH public key file. If provided, this key will be used instead of auto-generating a new SSH key. Leave empty to auto-generate. | `""` (empty - auto-generate) | No |
| `tls_key_algorithm` | Algorithm for auto-generated SSH key (only used when `ssh_public_key_file` is empty) | `"RSA"` | No |

### Accessing the PSE VMs

Once deployed, you can SSH to the PSE VMs using:

**With auto-generated key:**
```bash
ssh -i ./<name_prefix>-key-<random_suffix>.pem zpse-admin@<pse_vm_private_ip>
```

**With your own key:**
```bash
ssh -i ~/.ssh/id_rsa zpse-admin@<pse_vm_private_ip>
```

**Note:** The default admin username for PSE VMs is `zpse-admin` (configurable via `pse_username` in the VM module).

### Security Best Practices

1. **Never commit private keys to version control**
2. **Use existing SSH keys for production deployments**
3. **Restrict SSH key file permissions** (chmod 600 for private keys, 644 for public keys)
4. **Rotate SSH keys regularly**
5. **Use different keys for different environments** (dev, staging, production)
6. **Consider using SSH certificate authorities** for enterprise deployments

## Additional Resources

- [Zscaler Private Access Documentation](https://help.zscaler.com/zpa)
- [Azure Linux VM SSH Documentation](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/ssh-from-windows)
- [Terraform Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
