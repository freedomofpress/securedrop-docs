********************
Migration from Tails
********************

.. toctree::
   :maxdepth: 2
   :caption: Migration from Tails
   :hidden:

   migrate_install_qubes
   journalist_migration
   admin_migration
   removing_gpg_passphrase

.. _migration_overview:

Tails-based components of SecureDrop are no longer needed, and the Tails version of SecureDrop will **no longer be supported** by the end of 2027. This guide will help you migrate your Tails-based Admin and Journalist Workstations to the new Qubes-based Workstations.

If you were not previously using a Qubes-based SecureDrop Workstation and this is your first experience with Qubes, we recommend you consult :doc:`/admin/securedrop_for_admins`, :doc:`/admin/using_qubes` and the updated :doc:`/appendices/glossary` before beginning your migration.

Background
----------

The Tails-based version of SecureDrop was based on three "workstations": 

- The Journalist Workstation, where Journalists downloaded new submissions or replied to Sources.
- The Secure Viewing Station (or SVS), where journalists decrypted and viewed submissions.
- The Admin Workstation, used by Administrators to administer the SecureDrop servers. 

Each of these workstations was actually an individual USB flash drive with the `Tails <https://tails.net>`__ operating system installed, used to boot a laptop for each role. In the case of the SVS, this was always a physically air-gapped laptop.

A key feature of SecureDrop is that Journalists can receive messages and files from unknown Sources without risking the security of their own machines and networks. This was accomplished by keeping the SVS physically air-gapped; to view any submission, Journalists would have to download them using a Tails Journalist Workstation, transfer them to an encrypted USB flash drive, and physically take that drive to the separate Secure Viewing Station for decryption and viewing.

Development on the successor to this Tails-based version of SecureDrop, initially called *SecureDrop Workstation*, began in 2017. This new version of SecureDrop replaces the system of Tails USB drives and air-gapped laptops with a single Workstation based on `Qubes OS <https://qubes-os.org>`__. The security-focused features of Qubes OS were leveraged to reproduce the security of an air gap but on a single laptop thanks to :doc:`isolated virtual machines</introduction/securedrop_qubes>`. For a deeper comparison between the Tails- and Qubes-based SecureDrop versions, see the :ref:`FAQ<faq_sdw_vs_tails>`.

In the `pilot <https://securedrop.org/news/piloting-securedrop-workstation-qubes-os/>`__ and `open beta <https://securedrop.org/news/securedrop-workstation-1_0_0-released/>`__, a Tails-based Admin Workstation was still needed for administration tasks. 

.. TODO link to SDW 2.0.0 blogpost

As of late 2026, administrative tasks can be performed on a Qubes-based Admin Workstation. SecureDrop has transitioned completely to Qubes-based Workstations instead of the previous Tails-based USB flash drives.

.. TODO link to Tails docs. 

YubiKey Support
---------------

At present, using a YubiKey is **not supported** by the Qubes-based SecureDrop Workstation. If your organization has Journalists or Administrators using YubiKeys, do not migrate at this time. A future release will support using a YubiKey.

Hardware overview
---------------------

Workstations
^^^^^^^^^^^^

.. include:: /admin/installation/index.rst
    :start-after: .. _install_overview_workstations:
    :end-before: .. _install_overview_servers:

Hardware requirements for new SecureDrop Workstations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Qubes OS has different hardware requirements compared to Tails. You may have to procure new Qubes-compatible laptops that meet SecureDrop's requirements in lieu of re-using the laptops you have been using with Tails. 

.. include:: /admin/installation/hardware.rst
    :start-after: .. _hardware_workstations_overview:
    :end-before: .. _hardware_workstations_overview_end:

Printers
^^^^^^^^

SecureDrop now supports printing directly from the workstation where Source messages and files are decrypted and viewed.

.. include:: /admin/installation/hardware.rst
    :start-after: .. _hardware_printers_overview:
    :end-before: .. _hardware_printers_overview_end:

Other hardware
^^^^^^^^^^^^^^

There is no need to upgrade or reinstall the SecureDrop Application and Monitor servers. Likewise for the Network Firewall. The software, configuration, and hardware requirements for these devices are unchanged.

However, if you have been using SecureDrop for awhile, you may take this opportunity to audit your current server and firewall hardware, and replace it if it has reached end-of-life. See our complete hardware recommendations list for :ref:`servers <hardware_recommendations_servers>` and :ref:`firewalls <hardware_recommendations_firewall>`.

Migration scenarios
-------------------

- If you are starting with only the Tail-based workstations:
    1. :doc:`Install Qubes OS and SecureDrop Workstation packages</admin/migration/migrate_install_qubes>` on the desired number of laptops:
        - One laptop with the goal of creating a :ref:`Combined Workstation<glossary_combined_workstation>`.
        - Two laptops with the goal of creating separate :ref:`Admin<glossary_admin_workstation>` and :ref:`Journalist Workstations<glossary_journalist_workstation>`.

    2. Perform :doc:`Admin migration</admin/migration/admin_migration>` to create new Admin Workstation.
    3. Perform :doc:`Journalist migration</admin/migration/journalist_migration>` to create new Journalist Workstation.

    .. note:: Perform the above steps 2 and 3 on the same laptop to create a Combined Workstation.


- If you already have a Qubes Journalist Workstation (previously called a "SecureDrop Workstation") and simply want to install the administrative tools on it, turning it into a Combined Workstation:
    #. Perform the :doc:`Journalist migration</admin/migration/journalist_migration>` steps on your existing Qubes Journalist Workstation.

- If you already have a Qubes-based Journalist Workstation and want to migrate your Tails Admin Workstation to a separate Qubes-based Admin Workstation laptop:
    #. :doc:`Install Qubes OS and SecureDrop packages</admin/migration/migrate_install_qubes>` on the new laptop.
    #. Perform :doc:`Admin migration</admin/migration/admin_migration>` to create new Admin Workstation.

Decommissioning Tails Workstations
----------------------------------

After completing your migration and testing your new Qubes-based Admin and/or Journalist Workstations, securely decommission all your Tails USB Workstations.

.. include:: /includes/destroy_usb.txt
