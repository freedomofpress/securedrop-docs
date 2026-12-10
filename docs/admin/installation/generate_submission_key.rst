Generate the Submission Key
=============================

When a Source sends a message or file via SecureDrop, the :ref:`Application Server<glossary_application_server>` encrypts it with your instance's :ref:`Submission Key<glossary_submission_key>`. The secret part of this key is stored in an isolated ``sd-gpg`` qube on the Journalist Workstation. Messages and files sent through SecureDrop can only be decrypted on a Journalist Workstation using this secret key.

The Submission Key for your SecureDrop is only generated once. Then the public and secret parts of this key will be copied to their respective locations. 

If you have opted to perform your initial installation with **two laptops** (distinct :ref:`Admin<glossary_admin_workstation>` and :ref:`Journalist Workstations<glossary_journalist_workstation>`), then perform this step on the laptop that will become the **Journalist Workstation** only.


If your installation is with **one laptop** (a :ref:`Combined Workstation<glossary_combined_workstation>`), then perform this step on that laptop.

Generate the Submission Key
---------------------------
Generate the Submission Key by running the following command in a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**), replacing ``<Org Name>`` with your organization's name:

.. code-block:: sh

    securedrop-submission-key generate "<Org Name>"

