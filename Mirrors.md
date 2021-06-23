# Create a mirror

Please use **rsync://rsync.openmptcprouter.com/releases** to obtain a copy of the release directory (this clone https://download.openmptcprouter.com/refs/tags/).

_The current amount of data is nearing 1 TB as of May 2021. Each new release adds 5 GB._

Use **rsync://rsync.openmptcprouter.com/develop** to obtain a copy of develop directory (this clone https://download.openmptcprouter.com/develop/) and **rsync://rsync.openmptcprouter.com/packages** for all compiled packages for each releases (this clone https://packages.openmptcprouter.com/).

Due to current bandwidth constraints we kindly ask you to use something like rsync --bwlimit=8000 when initially pulling the data. Syncing the downloads share every 12 to 24 hours hours is ideal.

Once a mirror has been set up, feel free to contact us at contact@openmptcprouter.com so that it can be published on this page. This is only a convenience so that users can be made aware of available mirrors: there is no automatic load-balancing system that exploits mirrors. Users can choose to manually use a mirror if they find they have a better connectivity to it.
