Migrate Admin Workstation from Tails
=========================================

These steps will create a new :ref:`Admin Workstation<glossary_journalist_workstation>` from your existing Tails Admin Workstation USB flash drive. 

Typically you will perform these steps on a laptop where you have freshly :doc:`installed Qubes OS </admin/migration/migrate_install_qubes>`.

Alternatively, you may perform these steps on an :doc:`existing Journalist Workstation</admin/migration/journalist_migration>` laptop to turn it into a :ref:`Combined Workstation<glossary_combined_workstation>`.

Install SecureDrop Workstation package for Admin Workstation
-----------------------------------------------------------------

.. include:: /admin/installation/install_securedrop_packages.rst
    :start-after: .. _install_securedrop_package_admin:
    :end-before: .. _install_securedrop_package_admin_end:

Install Admin Workstation
-------------------------

.. include:: /admin/installation/install_admin_workstation.rst
  :start-after: .. _install_admin_workstation:

Import from Tails Admin Workstation
-----------------------------------

These steps will import the all the configuration options, SSH keys, Onion service details, and public keys for your SecureDrop from a Tails Admin Workstation USB flash drive to the ``~/.config/securedrop-admin`` direction on the ``sd-admin`` qube.

1. Open the file manager in the ``vault`` qube (|qubes_menu| **▸ Apps ▸ vault ▸ Thunar File Manager**).

2. Connect the USB flash drive to a USB port, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be 3 listings for the USB flash drive in the widget: one for the base drive, one for the Tails partition (labeled **Tails**), and a 3rd unlabeled listing (for the persistent volume). Choose the third listing.

3. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the persistent volume passphrase to unlock and mount it. When prompted, select the option to **Forget password immediately**.

4. In a ``dom0`` terminal (|qubes_menu| **▸** |faves_menu| **▸ dom0 Terminal**), run the ``securedrop-manage`` command to import the Admin Workstation settings and credentials:

.. code-block:: sh 

  securedrop-manage import --from=tails --target admin
  
The command will print out the imported details to confirm before proceeding.

5. To optionally import a KeePassXC database to the ``sd-admin-vault`` qube, run the following command:

.. code-block:: sh

  securedrop-manage import --from=tails --target journalist

6. After importing is successful, in the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the Admin Workstation USB drive. Shutdown the ``vault`` qube using the |blue_qube| Qubes Domains widget in the upper right panel. 

7. In an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**), run the following command to set up Tor access and SSH aliases for the SecureDrop servers:

.. code-block:: sh 

  securedrop-admin qubesconfig


.. note:: If the KeePassXC database imported from a Tails Admin Workstation USB to ``sd-admin-vault`` in these steps contains credentials you wish to use to log into SecureDrop Inbox, you will need to enable copy-paste from ``sd-admin-vault`` to ``sd-app``. See :doc:`/admin/onboarding/managing_clipboard`.

Test new Admin Workstation
--------------------------

Confirm user can unlock the Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_user_unlock:
  :end-before: .. _test_user_unlock_end:

Confirm KeePassXC database import
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you imported a KeePassXC database from a Tails Journalist Workstation in the previous steps, confirm it was correctly imported and you can access it.

1. Open KeePassXC in ``sd-admin-vault`` (|qubes_menu| **▸** |faves_menu| **▸ sd-admin-vault KeePassXC**).
2. Once KeePassXC has opened, select **Database ▸ Open database**, navigate to ``~/Persistent``, select ``Passwords.kdbx``, and click **Open**.
3. Enter the password for the database, if you set one. Otherwise, leave the password blank and click **Unlock**. If you receive an “Unlock failed” prompt, click **Retry with empty password**.

Confirm that the expected credentials are present and correct.

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_connectivity_to_servers:
  :end-before: .. _test_connectivity_to_servers_end:

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_web_interfaces:
  :end-before: .. _test_web_interfaces_end:


Decommission Tails Admin Workstation
------------------------------------

Once your migration is complete and you have verified it was successful, you should securely erase all Tails Admin Workstation USB flash drives.

.. include:: /includes/destroy_usb.txt

