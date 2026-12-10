Backing up and restoring Servers
================================

Maintaining regular backups helps guard against data loss and hardware failure. Having a recent backup will allow you to redeploy SecureDrop without changing onion addresses, recreating journalist accounts, or losing stored submitted files and conversation histories with Sources.

.. note:: Only the Application Server is backed up and restored, as it contains encrypted messages and files, and the Source Interface and Admin Interface onion addresses. The Monitor Server needs to be configured from scratch in the event of a hardware migration.

Minimizing disk use
-------------------

Since the backup and restore operations both involve transferring *all* of your SecureDrop's stored data over Tor, the process can take a long time.

Encouraging Journalists to regularly delete older, unneeded conversations will save time and improve reliability when doing backups.

.. tip:: Although it varies, the average throughput of an Onion Service is about 3 Mbps, or roughly 90 minutes for 2GB. Plan your backup and restore accordingly.

On the :ref:`Admin Workstation<glossary_admin_workstation>`, open an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**) and run:

.. code:: sh

       ssh app sudo du -sh /var/lib/securedrop/store

Compare the output of this command (which approximates the size of a backup archive) to the amount of free space in the ``sd-admin`` qube (run ``df -h``).

To increase the amount of storage available to ``sd-admin``, run the following command from a dom0 terminal (|qubes_menu| **▸** |faves_menu| **▸ dom0 Terminal**):

.. code:: sh

   qvm-volume extend sd-admin:private 10G

If you find you cannot perform a backup or restore due to this constraint, and have already deleted older data, :doc:`contact us for support </introduction/getting_support>`.

.. note:: Messages and files are deleted asynchronously and one at a time, so if you delete a lot at once, it may take a while for all of the deletions to complete. SecureDrop uses ``shred`` to securely erase files, which takes significantly more time than normal file deletion. You can monitor the progress of queued deletion jobs by logging in to the Application Server over SSH and running

    .. code:: sh
    
        sudo journalctl -u securedrop_rqworker

.. _backing_up:

Backing up
----------

Check connectivity
''''''''''''''''''

Open an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**) on your Admin Workstation and verify it is able to run Ansible and connect to the SecureDrop Servers.

.. code:: sh

   ssh app uptime

If this command fails, see :ref:`Troubleshooting <troubleshooting_admin_connectivity>`.

Create the backup
'''''''''''''''''

When you are ready to begin the backup, run

.. code:: sh

   securedrop-admin backup

The backup command will display updates on its progress as the backup is created. Run time will vary depending on connectivity and the number of messages and files saved on the Application Server.

When the backup action is complete, the backup will be stored as a compressed archive in ``~/.config/securedrop-admin``. The filename will begin ``sd-backup``, followed by a timestamp of when the backup was initiated, and ending with ``.tar.gz``. You can find the full path to the backup archive in the output of the backup command.

.. warning:: The backup file contains sensitive information! It should only be stored on the Admin Workstation, or on a dedicated encrypted backup USB flash drive.

.. include:: /includes/backup-warning.txt

Restoring from a backup
-----------------------

Prerequisites
'''''''''''''

To perform a restore, boot into the Admin Workstation and launch an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**). Ensure that your ``.tar.gz`` backup archive has been copied to ``~/.config/securedrop-admin``. (If you are using the same Admin Workstation as you did when you took the backup, the archive will already be in place).

If you are restoring data onto an existing instance (for example, for data recovery purposes), see :ref:`Restoring a Backup on an Existing Instance <restore_data>`.

If you are reinstalling SecureDrop and then restoring from a backup (for example, for hardware migration, operating system upgrade, or disaster recovery purposes), see :ref:`Migrating Using a Backup <migrating>`.

For other data recovery scenarios, see :ref:`Additional Information <additional_restore_info>` or :doc:`contact Support </introduction/getting_support>`.

.. _restore_data:

Restoring a backup on an existing instance
''''''''''''''''''''''''''''''''''''''''''

To restore an existing instance to a previous state, run the command:

.. code:: sh

   securedrop-admin restore sd-backup-2020-07-22--01-06-25.tar.gz

Make sure to replace ``sd-backup-2020-07-22--01-06-25.tar.gz`` with the filename for your backup archive.

This command attempts to restore message history, submitted files, source and journalist accounts, and configuration details for the Onion Services used by the web interfaces and SSH (if configured).

.. _migrating:

Migrating using a backup
-------------------------

Moving a SecureDrop instance to new hardware involves:

- Backing up the old instance and preserving configuration and credentials from the Admin Workstation;
- Installing SecureDrop on new hardware;
- Restoring the backup to the new instance and repairing credentials.

.. note:: If you need to restore from a backup from an instance configured to use SSH-over-LAN onto an SSH-over-Tor instance, you must either first update the target instance to use SSH-over-LAN or perform a data-only backup. See :ref:`Data-only Restores <additional_restore_info>` for more information.

.. note::  The instructions below assume that you are using the same Admin Workstation that was used to manage your old instance. If you are using a new Admin Workstation you will need to first install the securedrop-admin package and prerequisites on it. Then you may copy the config directory ``~/.config/securedrop-admin`` and backup archive from the old Admin Workstation to the new workstation (using an encrypted USB flash drive), and proceed with the instructions below.

#. If you have not already done so, :ref:`back up the existing installation <backing_up>`. The instructions below assume that the backup has been created and renamed ``sd-backup-old.tar.gz``.

#. Move the existing Admin Workstation SSH configuration out of the way. Open an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**) and run these commands:

   .. code:: sh

      ssh-add -D
      find ~/.ssh/ -type f -exec mv {} {}.bak \;

   .. note::
      You will be generating fresh SSH credentials for the Servers, and any other Admin Workstation USB flash drives will :ref:`have to be synchronized<multiple_admin_workstations>`.

#. Ensure your Admin Workstation is connected to a LAN port on your network firewall, and :ref:`configure the Admin Workstation's IP address <assign_static_ip_to_workstation>`.

#. Install Ubuntu 24.04 on the Application and Monitor Servers, following the :doc:`server setup instructions</admin/installation/prepare_servers>` to install with the correct settings, test connectivity, and set up SSH keys to allow for Admin Workstation access.

   .. note::

      You may need to wait approximately 10-15 minutes after installing Ubuntu 24.04 for the servers to become reachable via SSH.

#. Reinstall SecureDrop on the Servers, following the :doc:`installation instructions </admin/installation/index>`. During the configuration stage (``securedrop-admin sdconfig``), the values will be prepopulated based on the old instance's configuration, which is still stored in ``~/.config/securedrop-admin``. Press **Enter** to accept each value.

   Proceed through the installation by running
   ``securedrop-admin install`` then ``securedrop-admin localconfig``.
   If SSH-over-Tor is configured, run
   ``ssh app uptime`` and ``ssh mon uptime``  in the Terminal to verify SSH
   connectivity.

#. Restore from the old instance's backup (e.g. ``sd-backup-old.tar.gz``) using the Terminal command:

   .. code:: sh

       securedrop-admin restore sd-backup-old.tar.gz

   The restore task will proceed for some time.

#. Synchronize the Server and Admin Workstation's web interface config and authentication keys using the Terminal commands:

   .. code:: sh

      securedrop-admin install
      securedrop-admin localconfig

#. :doc:`Test the new instance </admin/installation/test_the_installation>` to verify that the web interfaces are available and the Servers can be reached via SSH.

#. If you have migrated to new hardware, ensure your old Servers have been decommissioned and/or destroyed by following the relevant sections of :doc:`our decommissioning documentation </admin/maintenance/decommission>`.

.. _additional_restore_info:

Additional information
----------------------

.. _restore_preserve_tor_config:

Data-only restores
''''''''''''''''''

The ``restore`` command normally restores both the data and the Tor configuration of an instance, including the onion addresses for your instance.

You may, however, restore data, such as submitted files, message history, and journalist and source accounts, without altering an instance's Tor configuration, with the following command:

.. code:: sh

   securedrop-admin restore --preserve-tor-config sd-backup-2020-07-22--01-06-25.tar.gz

If you require any assistance with migration or data recovery, please :doc:`contact Support</introduction/getting_support>`.
