# VersionProviderBase

## What Information Is Provided

Returns the most recent versions and locations of the software projects needed to make your systems run. This could be something like a dictionary that contains the url to your cloud files where you store your boot images, and what datacenter or zone the info is for. The possibilities are endless, and might not even be needed in your environment.

## Making Your Own Plugin

To make your own plugin you can simply extend the VersionProviderBase and implement the two required methods.

1. get_latest_versions()
2. get_latest_ipxe(project)

For an example see the included plugin in `static_version.py`