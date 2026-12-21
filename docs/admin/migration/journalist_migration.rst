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

Import from Tails Workstations
------------------------------

To create a Journalist Workstation that can communicate with your existing SecureDrop Servers, you'll need to import files from both the Secure Viewing Station (SVS) USB drive and either a Tails Admin or Journalist Workstation USB drive.

- From the Secure Viewing Station: the SecureDrop instance's :ref:`Submission Secret Key<glossary_submission_key>` used by SecureDrop Inbox to decrypt incoming messages and files. To protect this key, you will disable network access during the import process.

- From a Tails Admin or Journalist Workstation: the details needed for SecureDrop Inbox to connect to the authenticated :ref:`Onion Service<glossary_onion_service>` running on your :ref:`Application Server<glossary_application_server>`.

- Optionally, from a Tails Journalist Workstation: an existing Journalist KeePassXC database to allow the Journalist can continue using the saved credentials to log in to SecureDrop Inbox and unlock :ref:`Export Devices<glossary_export_device>`. If you also want to copy a Journalist KeePassXC database, use a Tails Journalist Workstation USB drive.

These steps will guide you through the automated process to import all these files to the needed locations on your new Journalist Workstation.

Import Submission Secret Key from SVS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Use the Network Manager widget in the upper right panel to disable your network connection. These instructions refer to the ``vault`` qube, which has no network access by default, but if the SVS USB is attached to another qube by mistake, this will offer some protection against exfiltration.

2. Open the file manager in the ``vault`` qube (|qubes_menu| **▸ Apps ▸ vault ▸ Thunar File Manager**).

3. Connect the SVS USB to a USB port, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be three entries for the USB in the section titled **Data (Block) Devices**. Choose the *unlabeled* entry (*not* the one labeled "TAILS") annotated with a ``sys-usb`` text that ends with a number, like ``sys-usb:sdb2``. That is the persistent volume.

|Attach TailsData|

4. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the SVS persistent volume passphrase to unlock and mount it. When asked if you would like to forget the password immediately or remember it until you logout, choose the option to **Forget password immediately**.

.. note::

  You will receive a message that says **Failed to open directory "TailsData"**. This is normal behavior and will not cause any issues with the subsequent steps.

|Unlock TailsData|

5. Open a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**). Once the terminal window opens, run the following command to import the submission key:

.. code-block:: sh 

    securedrop-manage import --from=tails --target journalist

6. Follow the command prompts to import the Submission Secret key. 

.. note::
  If there are multiple keys present on the device, ``securedrop-manage import --from=tails --target journalist`` will print the fingerprints of those keys for you to select which to use as the Submission Secret Key. You can open ``<source interface address>.onion/metadata`` in Tor Browser on another network-connected computer to check the correct key fingerprint used by your SecureDrop instance.

7. Once the Submission Secret Key import is complete, in the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the SVS USB drive.

8. Return to the waiting ``dom0`` terminal to complete the Onion Service details import.

Import Onion Service details from Tails Journalist or Admin Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Attach a Tails Journalist or Admin Workstation USB drive from which to import the Onion Service details.

2. Connect the Workstation USB to a USB port, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be three entries for the USB in the section titled **Data (Block) Devices**. Choose the *unlabeled* entry (*not* the one labeled "TAILS") annotated with a ``sys-usb`` text that ends with a number, like ``sys-usb:sdb2``. That is the persistent volume.

3. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the SVS persistent volume passphrase to unlock and mount it. When asked if you would like to forget the password immediately or remember it until you logout, choose the option to **Forget password immediately**.

.. note::

  You will receive a message that says **Failed to open directory "TailsData"**. This is normal behavior and will not cause any issues with the subsequent steps.

4. Follow the command prompts to import the Onion Service details and Journalist KeePassX database. 

5. Once the import is complete, in the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the Workstation USB drive. Shutdown the ``vault`` qube using the |blue_qube| Qubes Domains widget in the upper right panel. 

Verify import
~~~~~~~~~~~~~
 
Verify that the import was successful by running the following command in a dom0 terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**):

.. code-block:: sh 

   securedrop-manage validate --target journalist

If both imports were successful, re-enable the network connection using the Network Manager widget in the upper right panel.

.. note:: If you were prompted for a passphrase during import of the Submission Secret key, you will now need to remove the passphrase on ``sd-journalist.sec``. See :doc:`/admin/migration/removing_gpg_passphrase`.

Apply Journalist Workstation installation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/install_journalist.rst
  :start-after: .. _install_securedrop_workstation:
  :end-before: .. _end_install_securedrop_workstation:

When the command finishes, reboot the machine. After logging back in, you will have to run the preflight updater.

Import KeePassXC database from Tails Journalist Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If the KeePassXC database on the Tails Journalist Workstation was being used to store Journalist SecureDrop log in credentials and/or Export Device decryption passphrases you may also import it to the ``sd-journalist-vault`` qube. 

1. Open the file manager in the ``vault`` qube (|qubes_menu| **▸ Apps ▸ vault ▸ Thunar File Manager**).

2. Connect the Journalist Workstation USB to a USB port, then use the Devices Widget in the upper right panel to attach it to the ``vault`` qube. There will be three entries for the USB in the section titled **Data (Block) Devices**. Choose the *unlabeled* entry (*not* the one labeled "TAILS") annotated with a ``sys-usb`` text that ends with a number, like ``sys-usb:sdb2``. That is the persistent volume.

3. In the the ``vault`` file manager, select the persistent volume's listing in the lower left sidebar. It will be named ``N GB encrypted``, where N is the size of the persistent volume. Enter the SVS persistent volume passphrase to unlock and mount it. When asked if you would like to forget the password immediately or remember it until you logout, choose the option to **Forget password immediately**.

.. note::

  You will receive a message that says **Failed to open directory "TailsData"**. This is normal behavior and will not cause any issues with the subsequent steps.

|Unlock TailsData|

4. Open a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**). Once the terminal window opens, run the following command to import the submission key:

.. code-block:: sh 

    securedrop-manage import --from=keepassxc --target journalist

5. Follow the command prompts to import the desired KeePassXC database.

6. Once the KeePassXC database import is complete, in the ``vault`` file manager, right-click on the **TailsData** sidebar entry, then select **Unmount** and disconnect the Journalist Workstation USB drive.

Test new Journalist Workstation
--------------------------------

Confirm user can unlock the Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_user_unlock:
  :end-before: .. _test_user_unlock_end:

Confirm KeePassXC database import
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you imported a KeePassXC database from a Tails Journalist Workstation in the previous steps, confirm it was correctly imported and you can access it.

1. Open KeePassXC in ``sd-journalist-vault`` (|qubes_menu| **▸** |blue_qube| **▸ sd-journalist-vault ▸ KeePassXC**).
2. Once KeePassXC has opened, select **Database ▸ Open database**, navigate to ``~/Persistent/``, select ``Passwords.kdbx``, and click **Open**.
3. Enter the password for the database, if you set one. Otherwise, leave the password blank and click **Unlock**. If you receive an “Unlock failed” prompt, click **Retry with empty password**.

Confirm that the expected credentials are present and correct.

Test SecureDrop Inbox
~~~~~~~~~~~~~~~~~~~~~~

.. include:: /admin/installation/test_the_installation.rst
  :start-after: .. _test_journalist_workstation:
  :end-before: .. _test_journalist_workstation_end:


Decommission Tails Journalist Workstation and SVS
-------------------------------------------------

Once your migration is complete and you have verified it was successful, you should securely erase all Tails Journalist Workstation and SVS USB flash drives.

.. include:: /includes/destroy_usb.txt

.. |Attach TailsData| image:: images/attach_usb.png
  :width: 100%
.. |Unlock Tailsdata| image:: images/unlock_tails_usb.png
  :width: 100%
