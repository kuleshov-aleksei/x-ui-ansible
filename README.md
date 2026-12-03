# x-ui install script

This is an opionated installation procedure for x-ui using ansible

Playbook is made for `Ubuntu 22.04.2 LTS`, probably it should work with later versions

This playbook:
- Installs some tools like htop, iperf3, etc...
- Installs and configures certbot for automatic cert renewal
- Installs docker with docker compose plugin
- Installs x-ui from alireza0
- Automatically configures x-ui: script updates panel port, panel url, admin password, initial xray-config with my personal preferences like blocking connection to Russia, etc
- Configures telegram notifications
- Optionally installs openspeedtest
- Installs MTProto docker container
- Installs a SOCKS5 proxy restricted to an IP allowlist via iptables (`DOCKER-USER` chain)

# Usage

## Configuration

First of all, install ansible and external roles:

```
ansible-galaxy role install geerlingguy.certbot geerlingguy.docker
```

> [!IMPORTANT]
> Change global variables inside of `group_vars/vps.yaml`  
> Change inventory in `inventory.ini`: fill IP address of your VPS  
> Change per-host variables inside of `host_vars/<host>.yaml`

Set up secrets for telegram:
1. Copy `secrets_file.enc.template` to `secrets_file.enc`
2. Fill you telegram bot token - can be obtained from @botfather
3. Fill you id - can be obtained from @userinfobot
4. Execute `ansible-vault encrypt secrets_file.enc` and set your password

> [!TIP]
> Run playbook only on one host at a time because multiple bots can't use the same token

The SOCKS5 proxy (`configure-socks5` tag) only accepts connections from the IPs listed in `socks_allowed_ips` inside `playbook.yaml`. The allowlist is enforced with iptables rules in Docker's `DOCKER-USER` chain, because Docker-published ports bypass `ufw`/`INPUT`. A `socks5-firewall.service` oneshot unit re-applies the rules after every reboot.

To change who can use the proxy, edit `socks_allowed_ips` and rerun the playbook with the `configure-socks5` tag. The proxy listens on `socks_port` (IPv4 only).

## Execution

Run playbook:

```
ansible-playbook -i inventory.ini playbook.yaml -e @secrets_file.enc --ask-vault-pass --tags="requirements,nginx,configure-xray,mtproto"
```

You will be asked for password. Use password for encrypted secrets storage

Panel url and credentials will be shown in the output of the ansible script:

![credentials](./images/credentials.png)

MTProto link will be shown like here:

![mtproto-link](./images/mtproto-link.png)


Panel should be fully ready to configure inbounds. Select your desired domain for masking and start using VPN :)

## Steps after installation
# Inbounds configuration

Configure inbounds according to your preferences. Some tips while configuring vless:
- Use reality
- Set `destination` to `my.domain.com:8001` - nginx should listen on this port and provide a valid TLS certificate (self-stealing)
- DO NOT SET DESTINATION TO `my.domain.com:443` - you will get packet loop
- Set `SNI` to current `my.domain.com`

Check your domain after inbound configuration (`https://my.domain.com` - https, default ssl port)
Working page with a website from `nginx_upstream_website` should be able to load

If nothing loads, troubleshoot your setup. Otherwise, feel free to create clients

# Outbound configuration

By default, all connections will exit from your node. Configure Cloudflare WARP if necessary

# Debug

There are some helpers that can be useful for connection debugging like `iperf3` and `OpenSpeedTest`

Install some usefull stuff for checking remote server like [OpenSpeedTest](https://github.com/openspeedtest/Speed-Test) using tag `debug`:

```
ansible-playbook -i inventory.ini playbook.yaml -e @secrets_file.enc --ask-vault-pass --tags="debug"
```

Then, open http://my.domain.com:3000/ or https://my.domain.com:3001/

**Warning**: do not leave container running if you don't want to waste bandwidth (this endpoint can be discovered by anyone on the ethernet)

Use tag `stop_debug` to clean up open speed test

```
ansible-playbook -i inventory.ini playbook.yaml -e @secrets_file.enc --ask-vault-pass --tags="stop_debug"
```
