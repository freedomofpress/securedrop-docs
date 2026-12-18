Test the installation
=====================

Test the Admin Workstation
--------------------------

.. _test_admin_workstation:

.. _test_connectivity_to_servers:

Test connectivity to Servers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

During installation, we recommend enabling SSH over Tor for connecting to your SecureDrop Servers from the ``sd-admin`` qube. If you :doc:`disabled SSH over Tor</admin/reference/ssh_over_local_net>`, your Workstation will need to be directly connected to your firewall with the same network configuration and static IP address used :doc:`during installation</admin/installation/firewall_setup/network_firewall>`. 

You can use the Qubes App Menu shortcuts to open an ``sd-admin`` terminal and establish an SSH connection to either server in one action: |qubes_menu| **▸** |faves_menu| **▸ sd-admin SSH App Server** or **sd-admin SSH Mon Server**.

From an ``sd-admin`` terminal you can also manually open an SSH connection to each server:

.. code:: sh

   ssh app
   ssh mon

These SSH aliases and shortcuts should have been configured automatically by running the ``securedrop-admin localconfig`` command. If you're unable to connect via these methods, try using the verbose command format to troubleshoot: 

.. code:: sh

   ssh <username>@<app .onion>
   ssh <username>@<mon .onion>

.. tip:: Check the ``app-ssh.auth_private`` and ``mon-ssh.auth_private`` files in the ``~/.config/securedrop-admin`` directory in the ``sd-admin`` qube to find the ssh onion service addresses. The files contain one line with 4 colon-delimited fields. The address is the first 56-character field, just add a ``.onion`` at the end.

.. _test_connectivity_to_servers_end:

.. _sanity_check_server_installation:

Sanity-check the Server installation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

From an SSH session on each Server:

#. Check that you can execute privileged commands by running ``sudo su``.
#. Verify that you are booted into a grsec kernel: run ``uname -r`` and verify that the name of the running kernel ends with ``-grsec``.
#. Check the current applied iptables rules with ``iptables-save``. It should output *approximately* 50 lines.
#. You should have received an email alert from OSSEC when it first started. If not, review our :doc:`OSSEC Alerts Guide </admin/maintenance/server/ossec_alerts>`.

On the Application Server:

#. Check the AppArmor status with ``sudo aa-status``. Most importantly check that ``/usr/sbin/apache2`` is listed under ``enforce`` mode.

.. _sanity_check_server_installation_end:

.. _test_web_interfaces:

Test the web interfaces
~~~~~~~~~~~~~~~~~~~~~~~

The Source and Admin Interface can both be connected to using Tor Browser in ``sd-admin``, launched from a shortcut in the Qubes App Menu: |qubes_menu| **▸** |faves_menu| **▸ sd-admin Tor Browser**.

After Tor Browser updates and opens, you should see bookmarks in the bookmark bar for your Source and Admin Interfaces, as well this documentation.

#. Make sure the Source Interface is available, and that you can make a submission.

   - Open the Source Interface in Tor Browser by clicking on its desktop shortcut. Proceed through the codename generation (copy this down somewhere) and submit a test message or file.
   - Usage of the Source Interface is covered by our :doc:`Source User Manual <../../source/source>`.

#. Test that you can access the Admin Interface, and that you can log in.

   - Open the Admin Interface in Tor Browser by clicking on its desktop shortcut.  Enter your passphrase and two-factor code to log in.
   - If you have problems logging in to the Admin Interface, SSH to the Application Server and restart the time synchronization daemon to synchronize the time: ``sudo systemctl restart systemd-timesyncd``. Also check that your smartphone's time is accurate and set to network time in its device settings.

#. Test replying to the test submission.

   - While logged in (even as an admin user), you can send a reply to the test source submission you made earlier directly in the Admin Interface.
   - Usage of the Admin Interface is covered by our :doc:`Admin Interface</admin/reference/admin_interface>` page.

#. Verify that the test source account received the reply.

   - From the Source Interface use your previous test source codename to log in (or reload the page if it's still open) and check that the reply you just made is present.

.. _test_web_interfaces_end:

Confirm user can unlock the Workstation
---------------------------------------
.. _test_user_unlock:

Each user of any Journalist, Admin, or Combined Workstation needs to be able to successfully unlock the full disk encryption password and then enter the Qubes system user password. 

If you have just prepared a Workstation that will be used by someone else, confirm they have saved the full disk encryption password and Qubes system user password somewhere appropriate (see our :doc:`Passphrase guidance</appendices/passphrases>`) and are able to successfully unlock the Workstation and log in to Qubes. 

.. _test_user_unlock_end:

Test the Journalist Workstation
--------------------------------

.. _test_journalist_workstation:

After the preflight updater check is done, :ref:`SecureDrop Inbox<glossary_securedrop_inbox>` will launch. 

The Journalist who will be using the Workstation should log in using their SecureDrop username and password with their 2FA device. Verify that Sources are listed and messages and files can be downloaded, decrypted, and viewed. If necessary access the Source Interface of your SecureDrop to send a test message to confirm it is received and decrypted by SecureDrop Inbox.

.. _test_journalist_workstation_end:
