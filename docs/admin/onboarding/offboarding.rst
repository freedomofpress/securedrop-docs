Offboard Administrators and Journalists
==========================================

When Journalists and SecureDrop Administrators leave your organization, it is important to offboard them from SecureDrop.

.. important:: Additional measures may need to be taken if the user's departure is on unfriendly terms. These measures will vary depending on the circumstances and your own internal incident response
   procedures, and may include doing a full reinstall of SecureDrop. If you are in such a situation, feel free to :doc:`contact us </introduction/getting_support>` for further assistance.

Offboarding checklist
----------------------

- :doc:`Inform the SecureDrop Support </introduction/getting_support>` team that the user should be removed from any support Signal groups, and indicate if any new staff members should be added.
- Delete the user's account on the Admin Interface.
- Retrieve SecureDrop Workstations, Export Devices backup drive(s), and any other SecureDrop hardware or materials.
- If the user receives email alerts (OSSEC alerts or Daily Journalist Alerts), either directly or as a member of an email alias, remove them from those alerts and :ref:`set up someone new <ossec_guide>` to receive those alerts.
- (Circumstance-dependent) If you have specific concerns that the Submission Secret Key has been compromised, you should consider a full reinstall of SecureDrop. At minimum, you should :ref:`rotate the Submission Key <rotate_submission_key>`.

Additional steps for offboarding Administrators
------------------------------------------------

- If the departing user was your primary SecureDrop Administrator, designate the next person who will take over their function. Ideally, your outgoing Administrator will be able to provide as much training as possible on the use and maintenance of the system, as well as on your organizational policies (such as backup strategies, and so on) before they leave; if this is not the case, :doc:`contact the SecureDrop Support team </introduction/getting_support>`.
- We do not recommend enabling remote management for SecureDrop's network firewall. However, if your SecureDrop firewall can be accessed remotely, even if only from within your organization's network, you may want to rotate its login credentials.
- Back up and :ref:`rotate the SSH key <rotate_ssh_key>` to prevent unauthorized SSH access to the Application and Monitor Servers in the event that this user has retained their Admin SSH credentials.

.. _rotate_ssh_key:

Rotate SSH keys on the SecureDrop servers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you are concerned that the user may have a copy of the SSH key, you should rotate the key in the following manner.

#.  Create a new SSH keypair. From a terminal in ``sd-admin`` (|qubes_menu| **▸** |faves_menu| **▸ sd-admin Terminal**), run

    .. code:: sh

      ssh-keygen -t rsa -b 4096

    and make sure to change the key name. This is the only parameter you need to change. For example, instead of ``/home/user/.ssh/id_rsa``, call the key ``/home/user/.ssh/newkey``. You don't need a passphrase for the key.

    .. _ssh_add_pubkey:

#.  Copy new public key to the SecureDrop Servers. Copy the public portion of the key to the Application and Monitor Servers by running

    .. code:: sh

      scp -O /home/user/.ssh/newkey.pub scp://app

    and

    .. code:: sh

      scp -O /home/user/.ssh/newkey.pub scp://mon

#.  Add this key to the list of authorized keys. SSH to the Application Server and append this new key to the list of authorized keys by using

    .. code:: sh

      cat newkey.pub >> ~/.ssh/authorized_keys

    Be sure to use the command as above so that you append the key, instead of replacing the file. While you are still on the Application Server, you can then delete the file ``newkey.pub`` from wherever you scp'd it to (i.e. your home directory). Repeat this process with the Monitor Server.

#.  Rename SSH keys. Exit all SSH sessions and rename ``id_rsa`` and ``id_rsa.pub`` (the old SSH keys) to something else. For example,

    .. code:: sh

      mv /home/amnesia/.ssh/id_rsa /home/amnesia/.ssh/id_rsa_old
      mv /home/amnesia/.ssh/id_rsa.pub /home/amnesia/.ssh/id_rsa_old.pub

    Then, rename your ``newkey`` and ``newkey.pub`` to ``id_rsa`` and ``id_rsa.pub``.

#.  Test SSH connection. Test that you can still ssh into the Application and Monitor Servers (you can test by running ``ssh app host`` and ``ssh mon host`` from the ``sd-admin`` terminal).

#.  Restrict SSH access to the new key.

    .. important:: If you have other users who also have SSH access to the Application and Monitor Servers, the next step will revoke their access. Their public keys will have to be re-appended to the ``authorized_keys`` file on each server, as in step 3.

    From an ``sd-admin`` qube, run

    .. code:: sh

      securedrop-admin reset_admin_access

    This removes all other SSH keys, except for the new key that you are currently using, from the list of authorized keys on the Application and Monitor Servers.

.. _rotate_submission_key:

Rotate the Submission Key
---------------------------

The same :ref:`Submission Secret Key <glossary_submission_key>` is present on every Journalist or Combined Workstation. It is stored in the ``sd-gpg`` qube and used by SecureDrop Inbox to decrypt incoming messages and files. We recommend rotating the Submission Key under the following circumstances:

- If the user's departure was not amicable.
- If the user is still holding on to any Journalist or Combined Workstation. 
- If you have any other reason to believe the Submission Secret Key or an entire Journalist or Combined Workstation drive may have been copied or compromised.

Rotating the Submission key is a complex process. If you need to rotate your Submission Key we recommend you :doc:`contact SecureDrop support</introduction/getting_support>`, but here are some broad points to consider:

- Generate a new Submission Key on a Journalist or Combined Workstation. 
- The new Submission Secret Key needs to be added to the gpg keyring in ``sd-gpg`` on every Journalist and Combined Workstation. Use an LUKS-encryted USB drive (e.g. an :ref:`Export Device<glossary_export_device>`) to transfer the key between Workstations. 
- Keep the old Submission Secret Key so that submissions sent encrypted to the old key can still be decrypted.
- Use an Admin or Combined Workstation to install the new Submission Public Key on the Application Server. 


