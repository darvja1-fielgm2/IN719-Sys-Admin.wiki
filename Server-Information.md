We have 5 machines that are running different configurations and serve different purposes in our setup. 

[ad](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/ad) - ad.micro-agents.net - 10.25.100.2<br>
[mgmt](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/mgmt) - mgmt.micro-agents.net - 10.25.1.86<br>
[app](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/app) - app.micro-agents.net - 10.25.1.88<br>
[db](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/db) - db.micro-agents.net - 10.25.1.85<br>
[storage](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/storage) - storage.micro-agents.net - 10.25.1.84<br>

All of our machines run the [Puppet](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/wiki/Server-Information) client, while mgmt acts as our PuppetMaster. Through Puppet we can configure the machines to include different Puppet modules, however, all machines are running NRPE and NTP.

The Debian and Ubuntu machines (all exc. ad) have vim, mc, sudo, and bacula-file modules installed and managed via the PuppetMaster.

List of installed modules and config files [here.](https://github.com/darvja1-fielgm2/IN719-Sys-Admin/tree/master/modules)