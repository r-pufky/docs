# Encryption
OpenTofu was designed to place state and plan files on remote backends which
provided access control and encryption. [Local encryption at rest has been
provided in 1.7.0+][a]. Use encryption for local storage.

## Setup

!!! warning "Losing encryption keys will result in unreadable states and plans"

!!! tip "Examples use Bash"
    Fish shell requires slightly different syntax for process substitution.

    ``` bash
    -var-file=(gpg --quiet --decrypt secrets.tfvars.gpg | psub)
    ```

### GPG
Use [Hardware-backed GPG encryption](../../app/gpg/setup/README.md). This will
decrypt a GPG **tfvars** file and use process substitution to inject the
decrypted secrets with **-var-file**.

``` bash
# Generate a random key and encrypt for the GPG user ID.
pwgen -n 71 -C | head -n1 | gpg --armor --recipient {GPG ID} -e -o tofu.gpg
```

### Variables
Use aptly named variables for the state encryption key and rotation key. These
will enforce sane key policies, as well as allowing the rotation key to be
empty.

!!! abstract "variables.tf"
    0644 {USER}:{USER}

    ``` bash
    variable "state_key" {
      description = "State encryption key (Min 16 characters [1 letter, 1 number, 1 symbol])."
      type = string
      sensitive = true
      validation {
        condition = (
          length(trimspace(var.state_key)) >= 16 &&
          can(regex("[A-Za-z]", var.state_key)) &&
          can(regex("\\d", var.state_key)) &&
          can(regex("[^A-Za-z\\d]", var.state_key))
        )
        error_message = <<-EOT
          State encryption key must be a minimum of 16 characters:
          * one letter
          * one number
          * one special character
        EOT
      }
    }

    variable "state_key_rotate" {
      description = "Old state encryption key to rotate [SEE: terraform.tf] (Min 16 characters [1 letter, 1 number, 1 symbol])."
      type = string
      sensitive = true
      nullable = true
      default = null
      validation {
        condition = var.state_key_rotate == null || (
          length(trimspace(var.state_key_rotate)) >= 16 &&
          can(regex("[A-Za-z]", var.state_key_rotate)) &&
          can(regex("\\d", var.state_key_rotate)) &&
          can(regex("[^A-Za-z\\d]", var.state_key_rotate))
        )
        error_message = <<-EOT
          Use for rotating encryption keys. Place the original encryption key here.

          Old state encryption key must be null OR a minimum of 16 characters:
          * one letter
          * one number
          * one special character
        EOT
      }
    }
    ```

!!! abstract "secrets.tsvars.plain"
    0640 {USER}:{USER}

    ``` bash
    # Plain text state encryption key.
    state_key = "SuperSecretL33tPassw@rd!1"

    # Only define this if rotating keys.
    # state_key_rotate = "SuperSecretL33tPassw@rd!1"

    # Other secret variables that should be encrypted.
    db_root_pass = "some things"
    tofu_proxmox_token = "aaaa-bbb-ccc-dddd-1111"
    ```

``` bash
# Encrypt the secrets file and remove the plain text.
gpg --armor --recipient {GPG ID} -e -o secrets.tfvars.gpg secrets.tfvars.plain
shred -uvz secrets.tfvars.plain

# Show encrypted file.
gpg --decrypt secrets.tfvars.gpg

# Write decrypted file to disk for modification.
gpg --decrypt secrets.tfvars.gpg --output secrets.tfvars.plain
```

## [New / Unencrypted Projects][b]
Greenfield and unencrypted projects need to generate or import current state
and plan files unencrypted then encrypt them with the current **state_key**.

### Generate and Encrypt
!!! abstract "terraform.tf"
    0644 {USER}:{USER}

    ``` bash
    terraform {
      encryption {
        # Fallback to plaintext load if state/plan files are unencrypted.
        key_provider "unencrypted" "read" {}

        key_provider "pbkdf2" "state_key" {
          passphrase = var.state_key
          key_length     = 32
          iterations     = 600000
          salt_length    = 32
          hash_function  = "sha512"
        }

        method "aes_gcm" "state_key" {
          keys = key_provider.pbkdf2.state_key
        }

        state {
          method = method.aes_gcm.state_key

          fallback {
            method = method.unencrypted.read
          }
        }

        plan {
          method = method.aes_gcm.state_key

          fallback {
            method = method.unencrypted.read
          }
        }
      }
    }
    ```

``` bash
# Init project if new. GPG key touch required.
tofu init -var-file=<(gpg --quiet --decrypt secrets.tfvars.gpg)

# Generate a plan and apply. This will create encrypted state and plan files.
tofu plan -var-file=<(gpg --quiet --decrypt secrets.tfvars.gpg)
tofu apply -var-file=<(gpg --quiet --decrypt secrets.tfvars.gpg)
```

### Remove Plain Text Loading
Alternatively use [Rotating Keys](#rotating-keys) to automatically support
rotating keys.

!!! abstract "terraform.tf"
    0644 {USER}:{USER}

    ``` bash
    terraform {
      encryption {
        key_provider "pbkdf2" "state_key" {
          passphrase = var.state_key
          key_length     = 32
          iterations     = 600000
          salt_length    = 32
          hash_function  = "sha512"
        }

        method "aes_gcm" "state_key" {
          keys = key_provider.pbkdf2.state_key
        }

        state {
          method = method.aes_gcm.state_key
          enforced = true
        }

        plan {
          method = method.aes_gcm.state_key
          enforced = true
        }
      }
    }
    ```

## [Rotating Keys][c]
Configure OpenTofu to fallback to old encryption key to read files; writes will
occur with the new key.

!!! abstract "terraform.tf"
    0644 {USER}:{USER}

    ``` bash
    terraform {
      encryption {
        key_provider "pbkdf2" "state_key" {
          passphrase = var.state_key
          key_length     = 32
          iterations     = 600000
          salt_length    = 32
          hash_function  = "sha512"
        }

        # Fallback uses state_key_rotate to read and then write-back with the
        # new state_key.
        #
        # After updating fallback methods, run:
        #
        # tofu apply -refresh-only -var-file=<(gpg --quiet --decrypt secrets.tfvars.gpg)
        #
        # to rotate keys.
        key_provider "pbkdf2" "state_key_rotate" {
          passphrase = var.state_key_rotate
          key_length     = 32
          iterations     = 600000
          salt_length    = 32
          hash_function  = "sha512"
        }

        method "aes_gcm" "state_key" {
          keys = key_provider.pbkdf2.state_key
        }

        method "aes_gcm" "state_key_rotate" {
          keys = key_provider.pbkdf2.state_key_rotate
        }

        state {
          method = method.aes_gcm.state_key
          enforced = true

          fallback {
            method = method.aes_gcm.state_key_rotate
          }
        }

        plan {
          method = method.aes_gcm.state_key
          enforced = true

          fallback {
            method = method.aes_gcm.state_key_rotate
          }
        }
      }
    }
    ```

## Disable Encryption
Existing keys are required to disable encryption. See [documentation][d].

[a]: https://opentofu.org/blog/opentofu-1-7-0
[b]: https://opentofu.org/docs/language/state/encryption/#initial-setup
[c]: https://opentofu.org/docs/language/state/encryption/#key-and-method-rollover
[d]: https://opentofu.org/docs/language/state/encryption/#rolling-back-encryption
