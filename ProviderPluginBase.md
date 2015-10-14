# ProviderPluginBase

## How It Works

The ProviderPluginBase is the plugin that provides `server_data`. It has 7 methods in it that must be implemented.

1. get_server_by_name(name)
2. get_server_by_number(number)
3. get_server_by_mac(mac)
4. get_server_by_switch(switch_name, switch_port)
5. set_boot_status(server_number, boot_status)
6. set_boot_os(server_number, boot_os)
7. set_operational_status(server_number, operational_status)

An example using SQLAlchemy is provided. This data could come from LDAP, some other REST service, a message bus, or anywhere you can think of. You just have to create the plugin to do it.

## Making Your Own Plugin

To make your own plugin you have a couple of options. You can either subclass the ProviderPluginBase class or make your own and implement the methods listed above. Once that is complete you simply edit the `pigs_config.py` file to use your new plugin.