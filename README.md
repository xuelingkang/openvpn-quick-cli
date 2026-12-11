# openvpn-quick-cli

## Instructions

Scripts used to connect, disconnect, or check the status of OpenVPN. For Mac OS and Linux. Main scripts **vpnconnect**, **vpndisconnect**, **vpnstatus**.

## Steps

1. Clone this repository.
    ```shell
    git clone https://github.com/xuelingkang/openvpn-quick-cli.git ~/.openvpn-quick-cli
    ```
2. Add **bin** folder to your **PATH**
3. Put your client config to the folder named **clients** just like **example**
4. You can rewrite the default config by create **custom.properties**

## OpenVPN binary

`vpnconnect` resolves the executable at runtime, in this order:

1. `$OPENVPN_BIN`
2. `openvpn-bin=` in `custom.properties`, then in `default.properties`
3. `openvpn`, then `openvpn2`, from `PATH`
4. common install locations: `/opt/local/sbin/openvpn2`, `/opt/local/sbin/openvpn`, `/opt/homebrew/sbin/openvpn`, `/usr/local/sbin/openvpn`, `/usr/sbin/openvpn`

MacPorts ships the 2.x client as `openvpn2`, Homebrew and Linux distributions ship it as `openvpn`; both are picked up without extra setup. To pin one:

```properties
# custom.properties
openvpn-bin=/opt/local/sbin/openvpn2
```

