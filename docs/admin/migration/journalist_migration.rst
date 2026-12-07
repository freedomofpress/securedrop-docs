Migrate Journalist Workstation from Tails
=============================================

These steps will create a new :ref:`Journalist Workstation<glossary_journalist_workstation>` from your existing Tails Journalist Workstation USB flash drive. 

- Typically you will perform these steps on a laptop where you have freshly :doc:`installed Qubes OS</admin/migration/migrate_install_qubes>`.

- Alternatively, you may perform these steps on an :doc:`existing Admin Workstation</admin/migration/admin_migration>` laptop to turn it into a :ref:`Combined Workstation<glossary_combined_workstation>`.

Install SecureDrop Workstation package for Journalist Workstation
-----------------------------------------------------------------

.. include:: /admin/installation/install_securedrop_packages.rst
    :start-after: .. _install_securedrop_package_journalist:
    :end-before: .. _install_securedrop_package_journalist_end:

Import Submission Secret Key
-----------------------------

In order to decrypt submissions, you will need a copy of the `Submission Secret Key <https://docs.securedrop.org/en/stable/glossary.html#submission-key>`_ from your SecureDrop instance's Secure Viewing Station (SVS).

To protect this key and preserve the air gap, you will need to connect the SVS USB to a qube with no network access, and copy it from there to ``dom0``. You cannot directly copy and paste to ``dom0`` - instead, follow the steps below:

1. Use the Network Manager widget in the upper right panel to disable your network connection. These instructions refer to the ``vault`` qube, which has no network access by default, but if the SVS USB is attached to another qube by mistake, this will offer some protection against exfiltration.

2. Open the file manage in the ``vault`` qube (|qubes_menu| **▸ Apps ▸ vault ▸ Thunar File Manager**).

3. Connect the SVS USB to a USB port, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be three entries for the USB in the section titled **Data (Block) Devices**. Choose the *unlabeled* entry (*not* the one labeled "TAILS") annotated with a ``sys-usb`` text that ends with a number, like ``sys-usb:sdb2``. That is the persistent volume.

|Attach TailsData|

4. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the SVS persistent volume passphrase to unlock and mount it. When asked if you would like to forget the password immediately or remember it until you logout, choose the option to **Forget password immediately**.

.. note::

  You will receive a message that says **Failed to open directory "TailsData"**. This is normal behavior and will not cause any issues with the subsequent steps.

|Unlock TailsData|

5. Open a ``dom0`` terminal via |qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**. Once the terminal window opens, run the following command to import the submission key:

.. code-block:: sh 

    securedrop-manage import --from=tails --target journalist

Follow the command prompts to complete submission key import. 

.. note::
  If there are multiple keys present on the device, ``securedrop-manage import --from=tails --target journalist`` will print the fingerprints of those keys for you to select which to use as the Submission Secret Key. You can open ``<source interface address>.onion/metadata`` in Tor Browser on another network-connected computer to check the correct key fingerprint used by your SecureDrop instance.

6. Once the submission key import is complete, in the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the SVS USB.

7. If you were prompted for a passphrase during import, you will now need to remove the passphrase on ``sd-journalist.sec``. See :doc:`/admin/migration/removing_gpg_passphrase`.

.. _copy_journalist:

Import Onion Service details (and Journalist KeePassXC database)
----------------------------------------------------------------

SecureDrop Inbox connects to your SecureDrop's authenticated :ref:`Onion Service<glossary_onion_service>` to sync messages and files from Sources and Journalist replies. In order to do so, it will need the Onion Service address and authentication details found on a Tails Admin or Journalist Workstation USB drive.

An existing Journalist KeePassXC database can also be imported from a Tails Journalist Workstation so the Journalist can continue using the saved credentials to log in to SecureDrop Inbox and unlock :ref:`Export Devices<glossary_export_device>`. 

1. Locate an Tails Admin Workstation or Tails Journalist Workstation USB drive. Both hold the Onion Service address and authentication token; if you also want to copy a Journalist KeePassXC database, use the Tails Journalist Workstation USB drive.

2. Connect the USB drive to a USB port on the Qubes computer, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be 3 listings for the USB in the widget: one for the base USB, one for the Tails partition on the USB, labeled **Tails**, and a 3rd unlabeled listing, for the persistent volume. Choose the third listing.

3. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the persistent volume passphrase to unlock and mount it. When prompted, select the option to **Forget password immediately**.

4. In a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**), run the ``securedrop-manage`` command to import the Onion Service address and authentication token:

.. code-block:: sh 

    securedrop-manage import --from=tails --target journalist

The command will print out the imported details to confirm before proceeding.

5. If you used an Tails Admin Workstation USB drive, or you don't intend to copy a password database to this workstation (below), safely disconnect the USB drive now. In the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the USB drive.

.. include:: /admin/installation/install_journalist.rst
  :start-after: .. _install_securedrop_workstation:
  :end-before: .. _end_install_securedrop_workstation:

Test new Journalist Workstation
--------------------------------

.. TODO

Decommission Tails Journalist Workstation
-----------------------------------------

.. TODO

.. include:: /includes/destroy_usb.txt

.. |Attach TailsData| image:: images/attach_usb.png
  :width: 100%
.. |Unlock Tailsdata| image:: images/unlock_tails_usb.png
  :width: 100%