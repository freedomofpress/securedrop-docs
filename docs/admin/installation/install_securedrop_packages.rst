Install SecureDrop Workstation packages
=======================================

.. _install_securedrop_packages:

Next, you will install the SecureDrop packages necessary to configure the laptop into a Journalist, Admin or Combined Workstation.

.. _install_securedrop_package_one_laptop:

Combined Workstation (**one laptop** install)
---------------------------------------------

Install SecureDrop Workstation package for Combined Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. _install_securedrop_package_combined:

1. In a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) run the following commands to add the Qubes-Contrib repository: 

.. code-block:: sh

  sudo qubes-dom0-update -y qubes-repo-contrib
  sudo qubes-dom0-update --clean -y securedrop-workstation-keyring

2. The SecureDrop Release keyring will be installed on your machine. Wait 15 seconds for the key to be imported into the ``rpm`` database. Then then install the necessary SecureDrop packages and remove the Qubes-Contrib repo:

.. code-block:: sh

  sudo qubes-dom0-update --clean -y securedrop-workstation-dom0-config securedrop-admin-dom0-config
  sudo dnf -y remove qubes-repo-contrib

.. _install_securedrop_package_two_laptop:

Admin and Journalist Workstations (**two laptop** install)
-----------------------------------------------------------

If your installation target is two separate laptops, one to be an Admin Workstation and one to be a Journalist Workstation, perform the next steps on each respective laptop. 

Install SecureDrop Workstation package for Admin Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. _install_securedrop_package_admin:

1. In a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) run the following commands to add the Qubes-Contrib repository: 

.. code-block:: sh

  sudo qubes-dom0-update -y qubes-repo-contrib
  sudo qubes-dom0-update --clean -y securedrop-workstation-keyring

2. The SecureDrop Release keyring will be installed on your machine. Wait 15 seconds for the key to be imported into the ``rpm`` database. Then then install the necessary SecureDrop packages and remove the Qubes-Contrib repo:

.. code-block:: sh

  sudo qubes-dom0-update --clean -y securedrop-admin-dom0-config
  sudo dnf -y remove qubes-repo-contrib

.. _install_securedrop_package_admin_end:

Install SecureDrop Workstation package for Journalist Workstation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. _install_securedrop_package_journalist:

1. In a ``dom0`` terminal (|qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ Xfce Terminal**) run the following commands to add the Qubes-Contrib repository: 

.. code-block:: sh

  sudo qubes-dom0-update -y qubes-repo-contrib
  sudo qubes-dom0-update --clean -y securedrop-workstation-keyring

2. The SecureDrop Release keyring will be installed on your machine. Wait 15 seconds for the key to be imported into the ``rpm`` database. Then then install the necessary SecureDrop packages and remove the Qubes-Contrib repo:

.. code-block:: sh

  sudo qubes-dom0-update --clean -y securedrop-workstation-dom0-config
  sudo dnf -y remove qubes-repo-contrib

.. _install_securedrop_package_journalist_end: