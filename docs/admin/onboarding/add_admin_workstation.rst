Provision additional Admin Workstation
======================================

Caveats for managing configuration updates with multiple Admin Workstations
---------------------------------------------------------------------------

.. include:: /admin/reference/securedrop_admin.rst
  :start-after: .. _multiple_admin_workstations:

Overview
--------

Provisioning additional Admin Workstations is done using a backup and restore mechanism, in lieu of repeating the :doc:`initial installation instructions</admin/installation/index>`. Qubes OS provides integrated tools for making and restoring backups which are leveraged here to ensure your SecureDrop's secret keys and stored Source messages are safely transferred onto new Workstations.

At a high level, this process entails installing Qubes OS and the SecureDrop packages on a new laptop, making a fresh backup of an existing Admin Workstation, and then restoring that backup onto the new laptop. 

The entire provisioning process will take several hours to complete. You may provision multiple Admin Workstations using a single backup, but keep in mind this backup will contain credentials such as your Server SSH keys. You must take the same care with storing this backup as you would with any Workstation or Workstation backup, and you should :ref:`securely erase<admin_provision_destroy_backup_medium>` it after provisioning is completed. 

.. include:: /includes/workstation-backups.txt

1. Create a backup of an existing Admin Workstation
--------------------------------------------------------

Start with an existing Admin Workstation or Combined Workstation.

Select qubes to back up
~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/maintenance/workstation/backup_workstations.rst
  :start-after: .. _select_qubes_backup:
  :end-before: .. _select_qubes_backup_end:

- ``sd-admin``
- ``sd-admin-vault``
- any customized qubes that you may wish to preserve, and their templates (optional)

Perform the backup
~~~~~~~~~~~~~~~~~~

.. include:: /admin/maintenance/workstation/backup_workstations.rst
  :start-after: .. _perform_backup_sdw:
  :end-before: .. _backup_admin_workstation:

2. Create Qubes OS installation media
------------------------------------------------

If you have a **Qubes 4.3.2** installation drive that you recently created and verified, such as during the initial installation of SecureDrop or to provision a Workstation, you can skip to :ref:`admin_install_qubes_securedrop_packages`

Preparing your everyday computer
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/prepare_installation_media.rst
  :start-after: .. _prepare_everyday_computer:
  :end-before: .. _prepare_everyday_computer_end:

.. include:: /admin/installation/prepare_installation_media.rst
  :start-after: .. _download_verify_qubes:
  :end-before: .. _download_ubuntu:

Create Qubes OS installation media
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/prepare_installation_media.rst
  :start-after: .. _create_installation_media:
  :end-before: .. _create_installation_media_two_laptop_note:

.. _admin_install_qubes_securedrop_packages:

3. Install Qubes OS and SecureDrop packages
-------------------------------------------

Install Qubes OS on your new Admin Workstation.

.. include:: /admin/installation/install_qubes.rst
    :start-after: .. _apply_bios_updates_settings:
    :end-before: .. _install_qubes_end:

Install SecureDrop Workstation packages for Journalist Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/install_securedrop_packages.rst
    :start-after: .. _install_securedrop_package_admin:
    :end-before: .. _install_securedrop_package_admin_end:

4. Restore to new Admin Workstation
----------------------------------------

.. include:: /admin/maintenance/workstation/backup_workstations.rst
    :start-after: .. _rename_delete_redundant_qubes:
    :end-before: .. _restore_backup_qubes:

.. include:: /admin/maintenance/workstation/backup_workstations.rst
    :start-after: .. _restore_backup_qubes:
    :end-before: .. _restore_backup_qubes_note:

.. include:: /admin/maintenance/workstation/backup_workstations.rst
    :start-after: .. _restore_backup_qubes_note:
    :end-before: .. _reapply_journalist_workstation:

.. include:: /admin/maintenance/workstation/backup_workstations.rst
    :start-after: .. _reapply_admin_workstation:
    :end-before: .. _restore_custom_qubes_rpc:

.. include:: /admin/maintenance/workstation/backup_workstations.rst
    :start-after: .. _restore_custom_qubes_rpc:
    :end-before: .. _destroy_backup_medium:

5. Update credentials
-------------------------

.. _new_admin_update_credentials:

Add new Admin credentials in KeePassXC database
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Open the KeePassXC vault in ``sd-admin-vault`` (|qubes_menu| **▸** |faves_menu| **▸ sd-admin-vault KeePassXC**) on the new Workstation and delete entries that won't be used by the user of this Workstation.

1. Select each entry and hit the :kbd:`delete` key.
2. After you have deleted all the entires, right-click the **Recycle Bin** item under **Root** in the KeePassXC sidebar, and select **Empty**.

Add to the KeePassXC vault the needed credentials for the user of this new Workstation, such as their Admin Interface login. If it is a new user, you may :doc:`create the new user's account from the Admin Interface</admin/onboarding/add_user>` at this time and save the credentials directly into the KeePassXC vault.

Create new SSH key
~~~~~~~~~~~~~~~~~~

Open a terminal in ``sd-admin`` (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**) to run the following commands:

1. Rename the existing SSH keys:

.. code-block::

  mv ~/.ssh/id_rsa /home/user/.ssh/id_rsa.old
  mv ~/.ssh/id_rsa.pub /home/user/.ssh/id_rsa.pub.old

2. Create new SSH key:

.. code-block::

  ssh-keygen -t rsa -b 4096

3. Add old SSH key to ``ssh-agent``:

.. code-block::

  ssh-add ~/.ssh/id_rsa.old

4. Copy new key to Servers:

.. code-block::

  ssh-copy-id app
  ssh-copy-id mon

5. Delete the old key:

.. code-block::

  rm ~/.ssh/*.old

.. _test_new_admin_workstation:

6. Test new Admin Workstation
----------------------------------

Confirm user can unlock the Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_user_unlock:
  :end-before: .. _test_user_unlock_end:

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_connectivity_to_servers:
  :end-before: .. _test_connectivity_to_servers_end:

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_web_interfaces:
  :end-before: .. _test_web_interfaces_end:

.. _admin_provision_destroy_backup_medium:

7. Destroy backup medium
------------------------

Wipe (reformat) the LUKS-encrypted storage device that you used to store the SecureDrop configuration material.

.. include:: /includes/destroy_usb.txt
