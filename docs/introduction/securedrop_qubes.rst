SecureDrop and Qubes OS
=======================

To receive and reply to messages and files sent using SecureDrop, Journalists use a :ref:`Journalist Workstation<glossary_journalist_workstation>` — a specially configured laptop running the :ref:`SecureDrop Inbox<glossary_securedrop_inbox>` application integrated into the `Qubes operating system <https://qubes-os.org>`__.

SecureDrop is similarly managed by an Administrator using an :ref:`Admin Workstation<glossary_admin_workstation>` — a Qubes OS laptop with the tools needed for administering a SecureDrop instance installed and configured. 

Qubes OS is an open source, security-focused operating system. Unlike traditional operating systems, Qubes OS consists of multiple isolated virtual machines (called "qubes"). The isolation between qubes allows for a level of secure compartmentalization that is not typically possible in :ref:`other operating systems<faq_qubes_vs_virtual_machines>`. Qubes thus provides many `desirable security features <https://doc.qubes-os.org/en/latest/introduction/intro.html#features>`__, many of which SecureDrop directly leverages to protect Journalists and Administrators.

Key features of Qubes OS used by SecureDrop
--------------------------------------------

Submitted files are viewed in isolated in disposables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Qubes provides special one-time-use qubes called "disposables" which are created for a single purpose and then self-destruct. Journalists using SecureDrop receive files from untrusted Sources. To mitigate the risk of a submitted file containing malicious malware, files are each :ref:`viewed in their own individual disposable<view_in_disposable>` without network access. Any malware present in a submitted file will only be exposed to the limited environment of the disposable and won't easily gain access to the rest of the Workstation or persist after the disposable self-destructs. 

Isolation of the Submission Secret Key
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Encryption and decryption of messages and submitted files happens seamlessly using a dedicated network-isolated qube that holds the :ref:`Submission Secret Key<glossary_submission_key>`. This keeps the sensitive Secret Submission Key safely isolated from the rest of the Workstation environment.

Isolation of USB devices
~~~~~~~~~~~~~~~~~~~~~~~~

By default, Qubes provides a dedicated qube for managing attached USB devices, such as flash drives and other peripherals. Users must explicitly give permission for such devices to access a specific qube only. SecureDrop builds on top of this feature to implement a special workflow for printing or exporting files and conversation transcripts directly from SecureDrop Inbox without exposing the full Workstation to these USB devices.

----

For more information on using Qubes in the context of SecureDrop, see :doc:`Using Qubes OS</admin/using_qubes>`.

