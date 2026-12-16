# DevOps Learning Journey

## Session 01: Introduction to Vagrant and VirtualBox

### 1. What is VirtualBox?

VirtualBox is a virtualization software that allows users to create and run virtual machines (VMs) on their computers.

A virtual machine behaves like a separate computer but shares the physical resources of the host computer.

For example:
- Host machine: My MacBook.
- Virtualization software: VirtualBox.
- Guest operating system: Rocky Linux 9.

VirtualBox allows users to manually create, configure and manage virtual machines.

### 2. What is Vagrant?

Vagrant is a tool used to automate the creation, configuration and management of virtual development environments.

Instead of manually creating and configuring virtual machines one after another, Vagrant allows users to define the desired environment in a configuration file called a `Vagrantfile`.

Vagrant then uses a provider, such as VirtualBox, to create and manage the environment.

### 3. Difference Between VirtualBox and Vagrant

| VirtualBox | Vagrant |
|---|---|
| Creates and runs virtual machines. | Automates VM creation and management. |
| Can be used independently. | Uses a provider to create environments. |
| Allows manual configuration. | Uses configuration files to automate setup. |
| Runs virtual machines. | Helps manage their lifecycle. |

**Important:** Vagrant does not necessarily require VirtualBox. It supports other providers, including VMware and Docker.

### 4. Benefits of Using Vagrant

1. **Speed:** Automates repetitive virtual machine setup tasks.
2. **Consistency:** Helps developers work with environments that follow the same configuration.
3. **Reproducibility:** Allows development environments to be recreated using the same configuration.
4. **Automation:** Reduces the need for repetitive manual configuration.

### 5. Understanding Consistent Environments

Imagine a company has five developers who need identical development environments.

Without automation, each environment could be configured differently.

For example:
- Developer A: 4GB RAM.
- Developer B: 2GB RAM.
- Different operating system versions.
- Different software versions.

These differences could cause applications to behave differently.

With Vagrant, the company can define a shared configuration specifying the operating system, RAM, CPU and other settings.

Each developer can use that configuration to create a consistent environment.

### 6. What is a Vagrantfile?

A Vagrantfile is a configuration file containing instructions for creating and configuring a Vagrant-managed environment.

Example:

```ruby
config.vm.provider "virtualbox" do |vb|
  vb.memory = "4096"
  vb.cpus = 2
end
```

This example specifies:
- 4096 MB (4GB) of RAM.
- 2 CPUs.

### 7. Important Vagrant Commands

| Command | Purpose |
|---|---|
| `vagrant --version` | Checks the installed Vagrant version. |
| `vagrant global-status` | Lists registered Vagrant environments. |
| `vagrant init` | Creates a Vagrantfile. |
| `vagrant up` | Creates and starts a Vagrant environment. |
| `vagrant ssh` | Connects to a Vagrant-managed virtual machine. |
| `vagrant halt` | Shuts down a Vagrant-managed VM. |
| `vagrant destroy` | Removes a Vagrant-managed VM. |

### 8. Practical Exercise: Checking My Environment

I ran the following commands on my Mac terminal:

**Command 1:**
```bash
vagrant --version
```

Output:
```text
Vagrant 2.4.9
```

This confirmed that Vagrant is installed.

**Command 2:**
```bash
VBoxManage list vms
```

Output:
```text
"Rocky Linux 9" {bb2e9360-b121-4984-a5f4-edec9025b309}
```

This confirmed that VirtualBox recognises my Rocky Linux 9 virtual machine.

**Command 3:**
```bash
vagrant global-status
```

Output:
```text
There are no active Vagrant environments on this computer!
```

Explanation:

My Rocky Linux virtual machine was created directly through VirtualBox, not through Vagrant. Therefore, it does not appear in Vagrant's list of managed environments.

### 9. Key Takeaways

- VirtualBox can create and run virtual machines independently.
- Vagrant automates the creation and management of virtual environments.
- Vagrant uses providers such as VirtualBox.
- A Vagrantfile defines the desired virtual machine configuration.
- Automation saves time and promotes consistency and reproducibility.
- A virtual machine created directly through VirtualBox does not automatically become a Vagrant-managed environment.

### 10. Knowledge Check

**Question:** Why would a company prefer Vagrant when creating development environments for multiple developers?

**Answer:** Vagrant saves time by automating environment creation and helps ensure developers use consistent configurations instead of manually setting up each virtual machine.

---

**Learning status:** Introduction to Vagrant and VirtualBox covered. Further practical Vagrant exercises pending.
