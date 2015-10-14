# DataFormatterProvider

## How It Works

Some of the request data comes in and may need to be formatted before its passed off to the ServerDataProvider, or some other plugin. This plugin allows you to to manipulate what switch, switch port, or mac address looks like before it is passed off to a ServerDataProvider plugin. The default plugin does no formatting changes.

## Making Your Own Plugin

To make your own formatter plugin you have a couple of options. The DataFormatterProvider is an abc class, and acts as an interface of sorts. You are not required to subclass this class, but that is the recommended way, but any class that has an init method that will take a single param, and has `format_switch`, `format_port`, and `format_mac` method implemented can be used. The return data is passed directly to a method in server_data_provider_plugin. The format of the return data only matters to your server_data_provider_plugin method so it can be formatted how ever you see fit. As long as this new class is somewhere in your $PYTHON_PATH then you can edit the `pigs_config.py` file and modify the `FORMATTER_PROVIDER_PLUGIN` setting accordingly.