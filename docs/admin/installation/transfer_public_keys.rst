Transfer public keys to Admin Workstation
=========================================

To configure the SecureDrop Servers, the Admin Workstation requires copies of the public keys associated with your SecureDrop. Now is a good time to copy these keys onto the Admin Workstation so they will be available when you install the servers at a later step.

.. _import_submission_key:

Import Submission Public Key
----------------------------

Earlier, you generated the Submission Key. The *public* half of this key needs to be imported to the correct location on the Admin Workstation.

Moving the Submission Public Key to ``sd-admin`` for a Combined Workstation (**one laptop** install)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you have opted to create a Combined Workstation, then you should have generated the Submission Key on the same laptop. The Submission Public Key simply needs to be copied from ``dom0`` to the ``sd-admin`` qube.

In a ``dom0`` terminal (|qubes_menu| **▸** |faves_menu| **▸ dom0 Terminal**), run the command:

.. code-block:: sh

  securedrop-submission-key export --target admin

Importing the Submission Public Key to ``sd-admin`` from separate Journalist Workstation (**two laptop** install)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you have opted to create distinct Admin and Journalist Workstations, then your Submission Key needs to be copied from the Journalist Workstation onto the Admin Workstation and placed in the ``sd-admin`` qube using a USB flash drive.

Export Submission Public Key from a Journalist Workstation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Start the ``vault`` qube using the Qubes Domains widget |blue_qube|.

.. TODO Screenshot, starting ``vault``

2. Insert a USB flash drive into your Journalist Workstation. You may use an encrypted drive such as an :ref:`Export Device<glossary_export_device>`, but it is not necessary for transferring public keys.

3. Open the Qubes Devices widget and find your newly inserted USB flash drive under **USB Storage** at the bottom of the list (indicated by the word **new** in blue). Attach it to the **vault** qube.

.. TODO Screenshot

4. From a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) run the following command to export your Submission Public Key to the USB drive:

.. code-block:: sh

    securedrop-generate-submission-key export --target usb

5. You will be prompted to select a location to export the key in the ``vault`` qube. Select your USB drive on the left and choose the location on the drive to save the key.

.. TODO Screenshot

6. Use the Qubes Devices widget to detach the USB flash drive. Then shut down the ``vault`` qube.

.. TODO Screenshot

.. _import_to_admin_workstation:

Import Submission Public Key onto the Admin Workstation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Start the ``sd-admin-usb`` qube using the Qubes Domains widget |blue_qube|.

.. TODO Screenshot

2. Insert the USB flash drive containing the exported Submission Public Key into the Admin Workstation.

3. Open the Qubes Devices widget and find your newly inserted USB flash drive under **USB Storage** at the bottom of the list (indicated by the word **new** in blue). Attach it to **sd-admin-usb**.

.. TODO Screenshot qubes devices menu attaching to sd-admin-usb

4. Open the file manager in ``sd-admin-usb`` (|qubes_menu| **▸** ``sd-admin-usb`` **▸ File Manager**).

5. Select your USB flash drive in the file manager to mount it.

.. TODO Screenshot sd-admin-usb file manager, opening usb drive

6. Find your Submission Public Key (called ``SecureDrop.asc``) and right-click on it. Select **Copy to another qube**. The destination qube should be ``sd-admin``.

.. TODO Screenshot right click on file in sd-admin-usb, copy to another qube. 
.. TODO Screenshot dom0 confirmation qvm-copy dialog

7. Your Submission Public Key has now been copied to ``sd-admin``. Open the file manager in ``sd-admin`` (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Files**) and navigate to the ``~/QubesIncoming/sd-admin-usb`` directory where you should see your key file, ``SecureDrop.asc``. 

.. TODO Screenshot file in directory

8. Move your Submission Public key to ``~/.config/securedrop-admin`` in ``sd-admin``. This is inside a hidden directory (``.config``), so it is not visible in the file manager. Right click on your key and **Cut** the file.

9. Enter ``~/.config/securedrop-admin/`` into the location bar of the file manager to take you to the destination directory. Paste the key file here. 

.. TODO Screenshot desired final state, key file in ~/.config/securedrop-admin in ``sd-admin``

Copy email alert public keys
----------------------------

SecureDrop sends different email alerts which are encrypted to a PGP secret key associated with specific recipient email addresses, as outlined :doc:`here<email_alerts>`.

Before proceeding, you will need to transfer the public keys for the email addresses which will receive the OSSEC and optional Daily Journalist Alerts to ``~/.config/securedrop-admin`` in the ``sd-admin`` qube on the Admin Workstation.

.. _copy_email_public_keys_usb:

Copy public keys using a USB flash drive
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can request the public keys from keyservers using the known fingerprint or email address, but it's best to copy the key from a trusted and verified source.

If you have your public keys available on another computer, copy them onto a FAT32 formatted USB drive that is readable by any operating system and follow the :ref:`same steps for importing the Submission Public Key<import_to_admin_workstation>` to place the public keys in the ``~/.config/securedrop-admin`` direction on ``sd-admin``. 


Import public keys from a keyserver
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Instead of manually transferring your email public keys, you can request them from keyservers using the known fingerprint. Looking a key up by email address or a shorter key ID format could cause you to obtain a wrong, malicious, or expired key. Instead, we recommend you type out your fingerprint in groups of four (just like GPG prints it) enclosed by double quotes. The reason we suggest this formatting for the fingerprint is simply because it's easiest to type and verify correctly. In the code below simply replace ``<fingerprint>`` with your full, space-separated fingerprint:

Using an ``sd-admin`` terminal (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**), download your key and import it into the local keyring: ::

    gpg --recv-key "<fingerprint>"

.. note:: It is important you type this out correctly. If you are not copy-pasting this command, we recommend you double-check you have entered it correctly before pressing enter.

Again, when passing the full public key fingerprint to the ``--recv-key`` command, GPG will implicitly verify that the fingerprint of the key received matches the argument passed.

.. caution:: If GPG warns you that the fingerprint of the key received does not match the one requested **do not** proceed with the installation. If this happens, please email us at securedrop@freedom.press.

Next we export the key to a local file. ::

    gpg --export -a "<fingerprint>" > ossec.pub

Copy the key to a directory where it's accessible by the SecureDrop installation: ::

    cp ossec.pub ~/.config/securedrop-admin/

The fingerprint is a unique identifier for an encryption (public) key.  The short and long key ids correspond to the last 8 and 16 hexadecimal digits of the fingerprint, respectively, and are thus a subset of the fingerprint. The full fingerprint must be the entire 40 hexadecimal digit GPG fingerprint for this same key, with all capital letters and no spaces. The following command will retrieve and format the fingerprint per our requirements: ::

    gpg --with-colons --fingerprint "<fingerprint>" | grep "^fpr" | cut -d: -f10

Custom CA certificate
~~~~~~~~~~~~~~~~~~~~~

The Postfix configuration enforces certificate verification, and requires both a valid certificate and STARTTLS support on the SMTP relay. By default the system CAs will be used for validating the relay certificate.

If you need to provide a custom CA to perform the validation, copy the cert file to the ``~/.config/securedrop-admin`` directory on ``sd-admin`` using the same procedure :ref:`described above<import_to_admin_workstation>`, and add a new variable to ``~/.config/securedrop-admin/site-specific``: ::

    smtp_relay_cert_override_file: MyOrg.crt

where ``MyOrg.crt`` is the filename. The file will be copied to ``/etc/ssl/certs_local`` on the server and the system CAs will be ignored when validating the SMTP relay TLS certificate. Be sure to save ``~/.config/securedrop-admin/site-specific`` when you are finished.


