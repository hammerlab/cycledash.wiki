CycleDash runs under user `cycledash` on hammerlab-dev3.hpc.mssm.edu using Gunicorn, unicornherder and upstart.

To push a new version of cycledash, you need to update the files in `/home/cycledash/cycledash`. For example:

```bash
cd cycledash
git pull
node install  # ... if dependencies have changed
gulp prod
```

At this point, unicornherder should see the changes and restart Gunicorn. You should not need to become the `cycledash` user to run these commands, so long as you're in the `cycledash` group.

unicornherder itself is run via upstart. If you need to change the configuration, run:

```bash
sudo vim /etc/init/cycledash.conf
sudo stop cycledash && sudo start cycledash
```

You can look for errors in your configuration by tailing `/var/log/cycledash.log` and `/var/log/messages`.

The upstart script sources the `ENV.sh` file so, if you change that, you'll need to restart the service.