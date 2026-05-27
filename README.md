# Ansible GitLab Setup

This Ansible project automates the installation and configuration of a GitLab Community Edition (CE) server and a GitLab Runner on a Ubuntu-based system.

## Project Structure

The project is organized into three main roles:

- **`common`**: Handles basic system preparation, including updating the package cache, installing essential utilities (curl, wget, git, etc.), and setting the system timezone.
- **`gitlab`**: Manages the installation of GitLab CE, deploys the configuration file (`gitlab.rb`), and ensures the GitLab service is running.
- **`gitlab_runner`**: Installs the GitLab Runner, automatically fetches the registration token from the local GitLab instance, and registers the runner with the specified configuration.

## Prerequisites

- Ansible installed on your control node.
- SSH access to the target server(s).
- Target server(s) running a compatible Linux distribution (configured for Ubuntu/Debian).

## Configuration

Main variables are located in `group_vars/all.yml`:

- `server_timezone`: The timezone to set on the server (e.g., `Asia/Jakarta`).
- `gitlab_domain`: The domain name or IP address for the GitLab instance.
- `gitlab_external_url`: The full URL used to access GitLab.
- `gitlab_runner_name`: Name for the registered GitLab Runner.
- `gitlab_runner_executer`: The executor to be used by the runner (default: `shell`).
- `gitlab_runner_tags`: A list of tags to assign to the runner.

The inventory is defined in `inventory/host.ini`. Update the `gitlab_server` group with your target host's IP and user.

## Usage

1. **Update Inventory**: Modify `inventory/host.ini` with your server details.
2. **Review Variables**: Adjust settings in `group_vars/all.yml` as needed.
3. **Run Playbook**: Execute the following command to start the deployment:

   ```bash
   ansible-playbook -i inventory/host.ini site.yml
   ```

## Roles Detail

### Common
- Updates `apt` cache.
- Installs: `curl`, `wget`, `git`, `htop`, `net-tools`, `ca-certificates`, `gnupg`, `openssh-server`.
- Sets the system timezone.

### GitLab
- Adds the official GitLab CE repository.
- Installs `gitlab-ce`.
- Templates `gitlab.rb` for configuration.
- Triggers `gitlab-ctl reconfigure` via handler upon changes.

### GitLab Runner
- Adds the official GitLab Runner repository.
- Installs `gitlab-runner`.
- Dynamically retrieves the registration token from the GitLab instance using `gitlab-rails`.
- Registers the runner if it's not already registered.
