# aeon-migrate
Self contained migration script to move contents of ANY /home and various /etc config from ANY linux distro to an inserted TIKINSTALL USB stick

# Purpose

All Aeon Desktop installation media have a built in migration module that decrypts any detected Linux root partition, evaluates if it can find a /home btrfs subvolume, and if yes, offer to copy it, user accounts, and some select /etc config to the installation USB stick.

This copy is then restored to the system after Aeon is deployed.

Unfortunately, this installation-based migration flow has a few limitations
- Takes a lot of time, during which the system cannot be used because it's run from the installation media
- Requires btrfs on the system being migrated from
- Assumes an Aeon or Tumbleweed system, which makes it harder of users from other distros to migrate to Aeon

This tool seeks to address these problems
- Standalone; Users should be able to download and execute the script direct from GitHub
- Distro Neutral; Users should be able to migrate from any major Linux distribution
- Filesystem Neutral; Users should be able to migrate regardless of their current /home filesystem
- Non-disruptive; Should be able to run as a background task on a running system, allowing the system to be used while the migration copy on the USB stick is being populated

The general premise is that a user will insert a freshly imaged Aeon USB stick, and then run aeon-migrate.
aeon-migrate will then detect the Aeon USB Stick, mount it, confirm there is sufficient space to populate the migration copy, and then copy /home, user accounts, and select /etc config just like the existing Aeon installer migration modules

This means when the Aeon USB stick is used, it will not need to create a migration copy as it will already contain a full migration copy. Any Aeon installation should automatically have a populated /home, user accounts, and /etc config from the migrated system.

# Current Status

Early development
