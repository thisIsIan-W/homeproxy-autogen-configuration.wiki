# A Simpler Way to Generate ImmortalWRT (OpenWRT) Homeproxy Configuration

Please download the homeproxy installation package suitable for your machine architecture from [download link](https://fantastic-packages.github.io/packages/releases/23.05/packages/). Packages from other sources are not guaranteed to work!

For updates, please first completely uninstall the local homeproxy, then download and install the latest package from the above link (please resolve any issues during installation on your own).

---

### Note:

This script only generates the UI configuration and does not check if the configuration is valid!

If you encounter execution errors or results that do not meet expectations, please raise an issue!

---

## User Manual

It is recommended to use editors like VSCode to modify the configuration.

1. Click the green `<> Code` button on the right side of the repository and download the zip package to your device, then customize the configuration in the `homeproxy_rules_definations_*.sh` file (detailed instructions below);
   1. Three different sample configurations are provided for reference.
2. Upload the two scripts to a device with [luci-app-homeproxy](https://fantastic-packages.github.io/packages/releases/23.05/packages/) installed. The directory can be arbitrary, but make sure they have execution permissions, and run the specified script.

```shell
# Ensure the current user is root (search for a solution if necessary)
root@ImmortalWrt:~#

# Install bash (skip if already installed)
opkg update
opkg install bash

# Ensure both scripts are in the same directory
# For example, after uploading the two scripts to the /tmp directory on ImmortalWRT or OpenWRT system (using XShell/MobaXterm/PuTTY, etc.):
cd /tmp

# Change the permissions of both scripts
chmod +x homeproxy_rules.sh
chmod +x homeproxy_rules_defination.sh

# Run the script to generate the configuration
bash homeproxy_rules.sh
```

3. Refresh the homeproxy interface in your browser, then:

   1. Manually add the proxy subscription and configure the corresponding outbound node for each custom node under `Node Settings - Node`.
   2. Go to the client settings:
      1. Modify the default outbound.
      2. Modify the DNS server outbound.
      3. Modify the DNS rule outbound.
      4. Adjust the rule set order (optional).

4. Save and apply.

   1. Ensure that **Clash dashboard version** is updated in the `Service Status` function.

---

## RULESET_URLS

You can use one of the following three formats. ***The order of all rule sets can be freely adjusted***.

### Format 1: Group by rule set (clearer rule hit display, but more tags and more manual changes required in the UI)

Refer to the `homeproxy_rules_defination_rulesets.sh` file.

### Format 2: Group by node (recommended; fewer tags mean fewer manual changes in the UI)

Refer to the `homeproxy_rules_defination_nodes.sh` file.

### Format 3: Group by airport

Refer to the `homeproxy_rules_defination_airports.sh` file.

---

### Notes

```shell
# Example of single-line format. You can press Enter after the | symbol for line breaks.
# DNS_SERVERS follow the same format.
RULESET_URLS=(
  "google|https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.srs"
  
  # If using a local rule set file, ensure the file exists at the specified path
  "telegram|
  /etc/homeproxy/ruleset/telegram.json"
)
```

```shell
# Example of multi-line format. You can press Enter after the | symbol for line breaks.
# DNS_SERVERS follow the same format.
RULESET_URLS=(
  "google|https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.json
  /etc/homeproxy/ruleset/googlefcm.srs
  /etc/homeproxy/ruleset/google.json"
  
  "google|
  https://github.com/MetaCubeX/meta-rules-dat/raw/sing/geo/geosite/google-cn.json
  /etc/homeproxy/ruleset/googlefcm.srs
  /etc/homeproxy/ruleset/google.json"
)
```

---

***Examples of incorrect syntax***

* DNS_SERVERS incorrect syntax follows the same format.

```shell
# Incorrect format 1:
RULESET_URLS=(
  "google|url
  "
)

# Incorrect format 2 (comments are not allowed in the URL list):
RULESET_URLS=(
  "google|url1
  #url2
  url3"
)
```

---

## DNS_SERVERS

Configure the ***DNS providers*** you want to use here.

* The naming convention is ***"label|urls"***;
* ***The first URL in the first configuration*** will be selected as the default DNS server;
* The format is the same as the custom rule set list above;
* URLs can be DoH/DoT domain names or IPv4/6 addresses;
* DNS servers can be freely added, deleted, or modified.

```shell
# You can add more below
DNS_SERVERS=(
  # A DNS provider named dns_server_google will be created
  "google|url"

  # Three DNS providers will be created, named dns_server_cloudflare_1, dns_server_cloudflare_2, and dns_server_cloudflare_3.
  # The URLs will be assigned to the above providers in sequence.
  "cloudflare|
  url
  url2
  url3"

  "tencent|url1
  url2"

  "opendns|url"
)
```
