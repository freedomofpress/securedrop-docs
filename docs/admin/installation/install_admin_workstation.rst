Install Admin Workstation
=========================

This step will install the Admin Workstation tools on a laptop with Qubes OS freshly installed. 

- If you are following a **one laptop** installation, you should perform this step on that same laptop to create a :ref:`Combined Workstation<glossary_combined_workstation>` that will be shared by Administrators and Journalists. 

- Otherwise, if you are following a **two laptop** installation, in the previous step you :doc:`generated your Submission Key</admin/installation/generate_submission_key>` on a laptop that will become your first :ref:`Journalist Workstation<glossary_journalist_workstation>`. Perform the following step on the **other** laptop, that which will become your first :ref:`Admin Workstation <glossary_admin_workstation>`.

.. note:: If you are following a **two laptop** installation, now is a good time to label which laptop is your first Admin Workstation and which is your first Journalist Workstation (if you have not already)!


.. _install_admin_workstation:

Open a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) and configure infinite scrollback for your terminal via **Edit ▸ Preferences ▸ General ▸ Unlimited scrollback**. This helps to ensure that you will be able to review any error output printed to the terminal during the installation.

When ready run the following command in the ``dom0`` terminal:

.. code-block:: sh

  securedrop-manage apply --target admin


This command will take approximately 30-60 minutes and 4GB of bandwidth, as it sets up multiple qubes and installs supporting packages. When the command finishes, reboot the machine. After logging in to Qubes, run the preflight updater and wait for it to finish.

Qubes App Menu Favorites
~~~~~~~~~~~~~~~~~~~~~~~~

Now that your Admin Workstation has been configured, the Qubes Application menu has been populated with shortcuts to many of the administrative tools you will need later in the installation process (and during ongoing maintenance of your SecureDrop). 

|admin_faves_menu|

.. |admin_faves_menu| image:: /images/admin_faves_menu.png
  :alt: Qubes Application Favorites menu, showing all Admin Tools