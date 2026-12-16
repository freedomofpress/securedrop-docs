.. _hardware_guide:

Hardware
========

This page outlines the required hardware components necessary to successfully install and operate a SecureDrop instance. For specific hardware recommendations, see :doc:`/appendices/hardware_recommendations`. If you have any questions, please :doc:`contact the SecureDrop Support team </introduction/getting_support>`.

.. note:: No matter what hardware you decide to use, it's important to be mindful of how long it will continue to receive security updates. Given the security requirements for a SecureDrop instance, any hardware that is no longer receiving security updates from the manufacturer will become more and more vulnerable over time. Once your hardware has reached its end-of-life (EOL), we recommend upgrading to newer, supported hardware. See our :ref:`hardware recommendations <hardware_recommendations_eol>` for a list of end-of-life dates for currently recommended hardware.

Hardware overview
-----------------

.. _Required Hardware:

For an installation of SecureDrop, you must acquire:

* 2 computers (with storage drives) to use as the SecureDrop Servers.
* A mouse, keyboard, and monitor (along with any necessary dongles or adapters) for installing the Servers.
* At least 2 Qubes-compatible laptops for dedicated :ref:`Journalist<glossary_journalist_workstation>` and :ref:`Admin Workstations<glossary_admin_workstation>` (recommended).
   * A single Qubes-compatible laptop for a :ref:`Combined Workstation<glossary_combined_workstation>`.
* A dedicated network firewall with at least 4 NICs.
* At least 3 ethernet cables.
* At least 4 USB flash drives.
   * USB flash drives are needed for many steps during the installation. You can get by with a single drive, but you will need to repeatedly reformat the drive at different steps.
   * We recommend a minimum of 4 USB flash drives for an efficient installation.
   * After installation, these drives can be repurposed as :ref:`Export Devices<glossary_export_device>`, used to :ref:`provision additional Workstations<provision_additional_workstations>`, or used to store backups. 
   
.. _Optional Hardware:

Additionally, you may want to consider the following purchases:

* A printer without wireless network support, to use in combination with the Journalist Workstation.
* Additional USB flash drives to use as Export Devices.
* Additional USB flash drives or other external drives to store backups.

Advice for users on a tight budget
----------------------------------

Although we recommend dedicated physical laptops for the Journalist and Admin Workstations, a single laptop can server as a Combined Workstation. This is a cheaper option for smaller newsrooms, where it's possible for Journalists and Administrators to share the same Workstation, or where a single person fulfills both roles. 

If you cannot afford to purchase new hardware for your SecureDrop instance, we encourage you to consider re-purposing existing hardware to use with SecureDrop. Since SecureDrop's throughput is significantly limited by the use of Tor for all connections, there is no need to use top of the line hardware for any of the Servers or the firewall.

If you choose to use recycled hardware, you should of course consider whether or not it is trustworthy; making that determination is outside the scope of this document.

.. warning::

   Apple Macintosh computers cannot be re-purposed, due to incompatibility with Qubes OS.

Required hardware
-----------------

Servers
^^^^^^^

We recommend using NUCs for the Servers and routinely test new models for compatibility. NUCs ("Next Unit of Computing") are comparatively inexpensive, compact, quiet, and low-power devices, which makes them suitable for deployment in a wide range of environments. Originally produced by Intel, ASUS has taken over production beginning with the 14th generation.

NUCs typically come as kits, and some assembly is required. You will need to purchase the RAM and solid state drive separately for each NUC and insert both into the NUC before it can be used. We recommend:

-  2x 240GB SSDs (2.5" or M.2, depending on your choice of kit)
-  1x memory kit of compatible 2x8GB sticks -  You can put one 8GB memory stick in each of the Servers.

There are a `variety of models <https://www.asus.com/us/content/nuc-overview/>`__ to choose from. We currently recommend the 11th through 14th generation NUC models. See our :ref:`hardware recommendations list <hardware_recommendations_servers>` for details on specific models.

.. note:: No matter what equipment you use, ensure you remove as much extraneous hardware as physically possible from your Servers. This could include: speakers, cameras, microphones, fingerprint readers, wireless, and Bluetooth cards.

Workstations
^^^^^^^^^^^^

.. _hardware_workstations_overview:

Each Admin or Journalist Workstation requires a Qubes-compatible laptop with the following specifications:

- 64-bit Intel processor with virtualization support
- a minimum of 32GB RAM
- sufficient disk space for the Qubes OS base install and SecureDrop software (a 128GB or greater SSD is recommended)

We recommend against a device that requires an external USB keyboard or other externally-connected devices, for security reasons. In practice this usually means that you should use a Qubes-compatible laptop. Not all laptops support Qubes, and some may require additional customization. We recommend (in order) either a Qubes-certified laptop, one of the laptop models we use for development and testing, or a laptop from the community-maintained Qubes Hardware compatibility list. See our :ref:`specific laptop recommendations <hardware_recommendations_workstations>` for more detail on each of these options.

.. _hardware_workstations_overview_end:

Network firewall
^^^^^^^^^^^^^^^^

You will need one physical computer that is used as a dedicated firewall for the SecureDrop Servers.

We recommend a 4 NIC network firewall and currently provide setup instructions for pfSense and OPNSense. You can :ref:`find our list of recommended hardware firewalls here.<hardware_recommendations_firewall>`

An acceptable alternative that requires more technical expertise is to :doc:`configure an existing hardware firewall </admin/installation/firewall_setup/network_firewall>`.

Two-factor device
^^^^^^^^^^^^^^^^^

Two-factor authentication is used when connecting to different parts of the SecureDrop system. Each Administrator and each Journalist needs a two-factor device. We currently support only one option for two-factor authentication:

* Your existing smartphone with an app that computes TOTP codes (e.g. FreeOTP `for Android <https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp>`__ and `for iOS <https://apps.apple.com/us/app/freeotp-authenticator/id872559395>`__).

.. include:: ../../includes/otp-app.txt

USB flash drives and other storage media
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Journalists use an encrypted USB flash drive, (referred to as an :ref:`Export Device<glossary_export_device>`) to export files or conversation transcripts to their everyday computer. Please review our :doc:`setup guide </admin/onboarding/provision_export_devices>` for additional background on setting up Export Devices.

You may want to consider enforcing write protection on Export Devices when attaching them to an everyday workstation that lacks the security protections of the Qubes OS. This can help prevent malware from spreading back to a Journalist Workstation.

The two main options to achieve write protection of Export Devices are:

- USB flash drives with a built-in physical write protection switch
- a separate USB write blocker device as used in forensic applications.

:ref:`USB drives that we have tested with physical write protection can be found here.<hardware_recommendations_usb>`

You will also need storage media to keep backups of your :doc:`Workstations</admin/maintenance/workstation/backup_workstations>` and :doc:`Application Server</admin/maintenance/server/backup_servers>`. You can store backups on USB flash drives, or external SSD/HDD devices. 

.. warning:: Flash-based media such as USB flash drives or external SSD devices must be powered on periodically to maintain data integrity. If you opt to store backups on flash-based storage instead of an external hard drive, make sure it is powered on at least every 6 months. 

One thing to consider is that you are going to have *a lot* of USB flash drives to keep track of, so you should consider how you will label or identify them and buy drives accordingly. Drives that are physically larger are often easier to label (e.g. with tape, printed sticker or a label from a labelmaker).

Monitor, keyboard, mouse
^^^^^^^^^^^^^^^^^^^^^^^^

You will need these to do the initial installation of Ubuntu on the Application and Monitor Servers.

Optional hardware
-----------------

This hardware is not *required* to run a SecureDrop instance, but most of it is still recommended.

.. _print_requirements:

Printers
^^^^^^^^

.. _hardware_printers_overview:

There are several requirements for a printer to be compatible with SecureDrop. Your printer should:

1. Support **driverless printing** standards
2. Have a **USB port**
3. Be offline, or at least have **no WiFi**

These requirements are expanded below.

Driverless
~~~~~~~~~~

SecureDrop implements driverless IPP printing to support a large selection of modern printers. Compatible printers can be easily identified by their support for the Apple AirPrint or Moipra standards:

.. figure:: /images/airprint.jpg

.. figure:: /images/moipra.jpg

You may consult Apple's `list of printers that support AirPrint <https://support.apple.com/en-us/HT201311#printers>`_, Moipra's `list of certified products <https://mopria.org/certified-products>`_, or OpenPrinting's `list of printers supporting driverless printing <https://openprinting.github.io/printers/>`_.

USB ports
~~~~~~~~~

SecureDrop only supports printing over USB, so ensure the printer you select has a **USB port**.

.. note::
  In rare cases, an AirPrint or Moipra-compatible printer with a USB port may not actually support IPP-over-USB, which is required for SecureDrop to use the printer. Check with the manufacturer if in doubt. 

Offline
~~~~~~~

To maintain the isolation of SecureDrop, it is essential that your printer not be shared with other computers and networks.

* Select a compatible printer with **no WiFi**. A printer that connects with USB only is best if you can find one, but compatible USB printers lacking *both* Ethernet and WiFi are rare.
* In the case of a printer with Ethernet and/or WiFi, **keep the printer offline** and **disabling WiFi** (if present).
* Use this printer exclusively with SecureDrop and do not connect it directly to other computers.

.. _hardware_printers_overview_end:

Backup storage
^^^^^^^^^^^^^^

It's useful to run periodic backups of the Servers in case of failure. We recommend buying an external hard drive to store server backups.

.. important::

   Like all storage media associated with SecureDrop, this drive should be encrypted and protected with a secure passphrase. We recommend encrypting the drive using LUKS. You can follow the same instructions used for :ref:`creating a LUKS-based Export Device<luks_encrypted_drive>`.
