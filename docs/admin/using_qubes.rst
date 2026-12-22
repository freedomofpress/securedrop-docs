Using Qubes OS
==============

This page provides an overview of some of the important Qubes-specific features and configurations that are relevant to installing, using, and maintaining SecureDrop Workstations. 

Overview
--------

Qubes OS is composed of multiple virtual machines (called "qubes") managed by the Xen hypervisor. Applications from many qubes run simultaneously are presented together in an integrated GUI. Special qubes are pre-configured to provide other qubes with managed access to the network or hardware devices. 

Each qube has its own filesystem, set of installed applications, and configuration. This has important consequences for system administration. Every qube has its own terminal and file manager. At different times during installation or maintenance of SecureDrop you may need to run terminal commands or manipulate files in a particular qube. It's always important to make sure you operating in the correct qube. 

``dom0`` is the special primary qube which runs the desktop environment and window manager. It has access to all other qubes, and a compromise of dom0 can be considered a compromise of the entire system. During :doc:`Installation</admin/installation/index>` and other administrative tasks, you will be obliged to run commands in a ``dom0`` terminal. At other times it is very important to avoid performing any tasks in ``dom0`` unintentionally.

Window border colors
----------------------

Qubes applies colored window borders to help keep you oriented when running applications in multiple qubes. Each window's border color is based on the qube within which that application is running. Note that multiple qubes can share the same border color. The intention is that window border color can be selected based on the expected security context of that qube (e.g. green for "safe" qubes and red for "dangerous" qubes).

|qubes_windows_screenshot|

Journalist Workstations apply a yellow border to the ``sd-app`` qube (where SecureDrop Inbox runs). Applications for viewing submitted views, such as a PDF viewer or LibreOffice, run in isolated disposable qubes which have a green border.

For more about colored window borders on Qubes, see `the Qubes OS documentation <https://doc.qubes-os.org/en/r4.3/introduction/getting-started.html#color-security>`_.

.. |qubes_windows_screenshot| image:: /images/screenshot_dispvm.png

Qubes App menu |qubes_menu|
---------------------------

The Qubes App menu is the built-in application launcher for opening applications in different qubes. It is opened by clicking the |qubes_menu| icon on the left side of the task bar at the top of the screen. On a fully provisioned Admin or Combined Workstation, most of the applications and shortcuts you'll need will be populated in the favorites submenu, accessed by selecting the |faves_menu| icon.

|admin_faves_menu|

To launch additional applications from any qube, you can select the |blue_qube| submenu and choose from the a list of qubes. For example, to launch a terminal in ``sd-log`` you would select |qubes_menu| **▸** |blue_qube| **▸ sd-log ▸ Terminal**.

Applications in ``dom0`` and system-level utilities are found in the |qubes_menu_gear| submenu. For example, to open a terminal in ``dom0`` you would select |qubes_menu| **▸** |qubes_menu_gear| **▸ Other ▸ xfce Terminal**.

.. |admin_faves_menu| image:: /images/admin_faves_menu.png
  :alt: Qubes Application Favorites menu, showing all Admin Tools

Qubes Devices widget
--------------------

The Qubes Devices widget lets you manage attached peripherals (such as USB flash drives or printers) and manually attach them to different qubes. Open the Qubes Devices widget by clicking the |qubes_devices_icon| icon on the right side of the task bar at the top of the screen.

Devices currently plugged in to the Workstation are sorted by category (e.g. **Block Storage**, **Printer**), and newly attached devices will have the word **NEW** in blue next to them.

|qubes_devices|

By selecting a device you can choose which qube to attach it to. 

|qubes_devices_attach|

On Journalist or Combined Workstations, USB flash drives and printers are usually auto-attached to the ``sd-devices`` qube to faciliate the :doc:`export/printing feature of SecureDrop Inbox</journalist/exporting_printing>`. If you need to attach a USB flash drive to a different qube, you can use the Qubes Devices widget to first detach the drive from ``sd-devices`` and then attach it to the desired qube.

For more information on the Qubes Devices widget, see `the Qubes OS documentation <https://doc.qubes-os.org/en/latest/user/how-to-guides/how-to-use-devices.html#general-qubes-devices-widget-behavior-and-handling>`__.

.. |qubes_devices| image:: /images/devices_widget.png
  :alt: The Qubes Devices widget

.. |qubes_devices_attach| image:: /images/devices_widget_attach.png
  :alt: Using Qubes Devices widget to attach a USB device to sd-devices

.. |qubes_devices_icon| image:: /images/qubes_devices.png
  :alt: Qubes Devices widget icon

Qubes Domains widget
--------------------

The Qubes Domains widget is used to view and manage the system's currently running qubes. For each running qube it displays live memory and CPU usage and provides shortcuts to launch a terminal/file manager in the qube, open the qube's settings, or shutdown the qube. 

To open the Qubes Domains widget, click the |blue_qube| icon on the right side of the task bar at the top of the screen.

|qubes_domains|

.. |qubes_domains| image:: /images/domains_widget.png
  :alt: The Qubes Domains widget

Using the clipboard
--------------------

Every qube has its own clipboard, similar to the clipboard of a Mac, Windows or Linux computer. For example, you can copy and paste text between different conversations in SecureDrop Inbox using the ``Ctrl+C`` and ``Ctrl+V`` keyboard shortcuts. This type of typical clipboard usage -- copy and paste in the same qube -- works *within* all qubes.

In addition, Qubes supports copying information *between* qubes. This is done by using `special keyboard shortcuts <https://www.qubes-os.org/doc/copy-paste/>`_, ``Ctrl+Shift+C`` and ``Ctrl+Shift+V``, in a four-step process. On a SecureDrop Workstation, this is disabled in many cases, consistent with the `principle of least privilege <https://en.wikipedia.org/wiki/Principle_of_least_privilege>`__.

The goal of this restriction is to minimize the risk of accidental pastes of sensitive content, and to reduce the attack surface for attempts to exfiltrate information.

Administrators can configure additional exceptions to this policy; please see the section :doc:`Managing Clipboard Access </admin/onboarding/managing_clipboard>` of the admin guide for more information.

Network architecture
--------------------

.. _Networking Architecture:

One key security feature of Qubes OS is that it enables users to configure the appropriate level of network access for each qube. By design, the Qubes OS host domain, ``dom0``, does not have any network access. On fully provisioned SecureDrop Workstations, qubes where the KeePassXC password databases are stored similarly do not have network access.

All network access in Qubes is managed by two qubes, ``sys-net`` and ``sys-firewall``. Qubes with network access first connect to ``sys-firewall`` which manages firewall rules applied to each qube. In turn, ``sys-firewall`` connects to ``sys-net`` which provides the actual connection to the network. 

Journalist Workstation networking architecture
----------------------------------------------

On a Journalist Workstation, access to the network is tightly controlled in order to prevent adversaries from exfiltration of messages and files sent by Sources, replies, or encryption keys. Specifically, the following qubes have no network access:

- ``sd-app``, which runs :ref:`SecureDrop Inbox<glossary_securedrop_inbox>`, and holds decrypted messages, replies, and submitted files.
- ``sd-viewer``, which is the template for disposable qubes used for opening and viewing attachments.
- ``sd-gpg``, which holds the Submission Secret Key required to decrypt messages, replies, and submitted files.
- ``sd-devices``, which passes exported files and conversation transcripts through to USB devices like printers and encrypted USB flash drives.
- ``sd-journalist-vault``, which contains the Journalist's KeePassXC vault.

.. note::

   If you attempt to directly access the network in any of these qubes, it will not work. That is the expected behavior.

Because SecureDrop Inbox must connect to the SecureDrop :ref:`Application Server<glossary_application_server>` in order to send or retrieve messages, files, and replies, it can communicate through Qubes-internal Remote Procedure Calls (RPCs) with another qube, ``sd-proxy``, which can only access the open Internet through the Tor network.

Like all networked qubes, ``sd-proxy`` uses the ``sys-firewall`` service to connect to the network, which is provided via ``sys-net``. All three qubes must be running for SecureDrop Inbox to successfully connect to the server.

.. important::

   The ``sd-proxy`` qube contains a sensitive authentication token required to access the SecureDrop API via Tor, and should not be attached to qubes that are unrelated to SecureDrop.

Installing additional software
------------------------------

The installation of SecureDrop's Journalist or Admin Workstation on top of Qubes OS is carefully managed to provide many security mitigations. While we hope to add advanced tooling and processing options for submitted files on the Journalist Workstation in the future, at this time we request that you do not change the configuration of the workstation or install additional software on it. If you have specific needs that you would like to discuss with us, please :doc:`contact us </introduction/getting_support>`.