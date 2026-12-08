Install Admin Workstation
=========================

This step will install the Admin Workstation tools on laptop with Qubes OS freshly installed. 

- In the previous step, you :doc:`generated your Submission Key</admin/installation/generate_submission_key>` on a laptop that will become a :ref:`Journalist Workstation<glossary_journalist_workstation>`. You should perform this step on that same laptop *only* if you intend to create a :ref:`Combined Workstation<glossary_combined_workstation>` that will be shared by Administrators and Journalists. 

- Otherwise, if you wish to create a dedicated :ref:`Admin Workstation <glossary_admin_workstation>`, you should use a second laptop upon which you have only installed :doc:`Qubes OS and the SecureDrop Workstation packages</admin/installation/install_qubes>`.

.. _install_admin_workstation:

Open a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) and configure infinite scrollback for your terminal via **Edit ▸ Preferences ▸ General ▸ Unlimited scrollback**. This helps to ensure that you will be able to review any error output printed to the terminal during the installation.

When ready run the following command in the ``dom0`` terminal:

.. code-block:: sh

  securedrop-manage apply --target admin


This command will take approximately 30-60 minutes and 4GB of bandwidth, as it sets up multiple qubes and installs supporting packages. When the command finishes, reboot the machine to complete the installation and set up. 

Qubes App Menu Favorites
^^^^^^^^^^^^^^^^^^^^^^^^
Now that your Admin Workstation has been configured, the Qubes Application menu has been populated with shortcuts to many of the administrative tools you will need later in the installation process (and during ongoing maintenance of your SecureDrop). 

|admin_faves_menu|

.. |admin_faves_menu| image:: /images/admin_faves_menu.png
  :alt: Qubes Application Favorites menu, showing all Admin Tools