Apply Admin Workstation configuration
=====================================

SecureDrop uses authenticated :ref:`Onion Services<glossary_onion_service>` as an additional layer of protection for accessing the :ref:`Admin Interface<glossary_admin_interface>` in Tor Browser and accessing the Application and Monitor servers directly over SSH (unless SSH-over-Tor is :doc:`disabled</admin/reference/ssh_over_local_net>`).

In order to access an authenticated Onion Service, you require its onion address and private key. 

The ``securedrop-admin`` utility will configure Tor Browser and SSH in ``sd-admin`` to provide these automatically, such as when accessing the Admin Interface or making SSH connections to the Servers via the Qubes App Menu favorites.

To perform this configuration open a terminal in ``sd-admin`` (|qubes_menu| **▸** ``sd-admin`` **▸ Xfce Terminal**), and run:

.. code:: sh

    securedrop-admin localconfig
