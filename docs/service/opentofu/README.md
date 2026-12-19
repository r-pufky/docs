# [OpenTofu][a]
Open-Source Infrastructure as Code. Fork of [Terraform][b] maintaining the
[MPL-2.0 license][c], [state encryption][d], and CNCF foundation support.


## Install

=== "Arch"
    ``` bash
    paru -S opentofu
    ```

=== "Debian"
    ``` bash
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://get.opentofu.org/opentofu.gpg | sudo tee /etc/apt/keyrings/opentofu.gpg >/dev/null
    curl -fsSL https://packages.opentofu.org/opentofu/tofu/gpgkey | sudo gpg --no-tty --batch --dearmor -o /etc/apt/keyrings/opentofu-repo.gpg >/dev/null
    sudo chmod a+r /etc/apt/keyrings/opentofu.gpg /etc/apt/keyrings/opentofu-repo.gpg

    echo \
      "deb [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main
    deb-src [signed-by=/etc/apt/keyrings/opentofu.gpg,/etc/apt/keyrings/opentofu-repo.gpg] https://packages.opentofu.org/opentofu/tofu/any/ any main" | \
      sudo tee /etc/apt/sources.list.d/opentofu.list > /dev/null
    sudo chmod a+r /etc/apt/sources.list.d/opentofu.list

    sudo apt-get update
    sudo apt-get install -y tofu
    ```

Create or convert the current project to use [encryption](encryption.md) if
not using a remote storage backend.



[a]: https://opentofu.org
[b]: https://developer.hashicorp.com/terraform
[c]: https://github.com/opentofu/opentofu

https://r4ven.me/en/virtualization/sozdanie-infrastruktury-v-proxmox-s-pomoshchyu-terraform-ili-opentofu/#input-data

https://search.opentofu.org/provider/bpg/proxmox/latest