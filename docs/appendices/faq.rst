Frequently Asked Questions
==========================

.. _faq_physically_hosted:

Why must SecureDrop be physically hosted?
-----------------------------------------

We are often asked if it is acceptable to run SecureDrop on cloud servers (e.g. Amazon EC2, DigitalOcean, etc.) or on dedicated servers in third-party datacenters instead of on dedicated hardware hosted in the organization. This request is generally motivated by a desire for cost savings and/or convenience. However: we consider it **critical** to have dedicated physical machines hosted within the organization for both technical and legal reasons:

* While messages and submitted files are stored encrypted at rest (via PGP) on the SecureDrop Application Server, they hit server memory unencrypted (unless the source used the GPG key provided to encrypt the contents first before submitting), and are then encrypted in server memory before being written to disk. If the machines are compromised then the security of source material uploaded from that point on cannot be assured. The machines are hardened to prevent compromise for this reason. However, if an attacker has physical access to the servers either because the dedicated servers are located in a datacenter or because the servers are not dedicated and may have another virtual machine co-located on the same server, then the attacker may be able to compromise the machines. In addition, cloud servers are trivially accessible and manipulable by the provider that operates them. In the context of SecureDrop, this means that the provider could access extremely sensitive information, such as the plaintext of submissions or the encryption keys used to identify and access the Onion Services.
* In addition, attackers with legal authority such as law enforcement agencies may (depending on the jurisdiction) be able to compel physical access, potentially with a gag order attached, meaning that the third party hosting your servers or VMs may be legally unable to tell you that law enforcement has been given access to your SecureDrop servers.

One of the core goals of SecureDrop is to avoid the potential compromise of sources through the compromise of third-party communications providers. Therefore, we consider the use of virtualization for production instances of SecureDrop to be an unacceptable compromise and do not support it. Instead, dedicated servers should be hosted in a physically secure location in the organization itself. While it is technically possible to modify SecureDrop's automated installation process to work on virtualized servers (for example, we do so to support our CI pipeline), doing so in order to run it on cloud servers is at your own risk and without our support or consent.

.. _faq_qubes_vs_virtual_machines:

How is using Qubes different from using virtual machines?
---------------------------------------------------------

Virtual machines that run on your Mac, Windows, or Linux machine (such as those created using VirtualBox, Parallels, and so on) are a "guest" on your machine, but still require a "host" operating system on top of which to run. These virtual machines are not designed as security tools; if the host OS is compromised, there are no protections for the guest OS, and some features (such as networking) allow communications between guest and host that can compromise the security of both.

In contrast, Qubes virtualization occurs at a lower level, under the `Xen hypervisor <https://xenproject.org>`_. This means that virtual machines (qubes) in a Qubes environment can run operating systems that are independent of each other and are not reliant on a host OS.

In addition, these virtual machines can be used to quarantine specific functions of your computer. For example, network access is provided via two or more qubes, and you can control which applications or files have access to a networked environment by connecting to or disconnecting from these qubes.

Finally, Qubes is designed to make it more difficult for malware to remain on your machine. A special kind of virtual machine called "disposable qube" (where SecureDrop Inbox documents :ref:`are opened<view_in_disposable>`) get destroyed after use. This means that if such a qube is infected with malware, its only way to persist is to break the strong security bariers of the hypervisor.

.. _faq_sdw_vs_tails:

How does the security of this system compare to using an air-gapped Secure Viewing Station?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The air-gapped Secure Viewing Station that was previously part of a SecureDrop setup offered strong protections against exfiltration of submission contents or encryption keys by adversaries. It lacked important protections that Qubes provides. On the other hand, vulnerabilities in Qubes OS or Xen Hypervisor may have a greater security impact than vulnerabilities in Tails, the operating system used on a Secure Viewing Station.

A typical Secure Viewing Station USB flash drive may have contained messages and files from multiple Sources and always contained the highly sensitive Submission Secret Key needed to decrypt them. An adversary who did manage to achieve a security compromise (e.g., through a vulnerability in a file viewer application) could have accessed these other files, and may have been able to exfiltrate them.

In spite of the air gap, this may be possible through physical channels used to transfer files off the Secure Viewing Station (e.g., USB flash drives), or by motivating the Journalist to perform an unsafe action (e.g., `scanning a QR code <https://securedrop.org/news/security-advisory-do-not-scan-qr-codes-submitted-through-securedrop-connected-devices/>`__).

Because the air-gapped Secure Viewing Station had no Internet access, updates could only be performed using another computer and a USB flash drive. In practice, newsrooms may not have updated their Secure Viewing Station in a timely manner, which could significantly worsen its security posture.

On a Qubes Journalist Workstation, any file received via SecureDrop is opened in a disposable qube that has no Internet access and no access to other files submitted via SecureDrop. The encryption keys are stored in a separate, networkless qube from the SecureDrop Inbox application.

Because every Qubes Journalist Workstation has Internet access, updates can be applied automatically as soon as they are available. SecureDrop Workstation enforces this by downloading and applying updates before the user logs into SecureDrop.

Qubes-based SecureDrop Worktations use hardware-assisted virtualization, which allows us to use custom kernels for its qubes. These custom kernels use the `grsecurity <https://grsecurity.net/>`__ patches which are also used on the SecureDrop servers, and provide additional mitigation against security vulnerabilities.

An attacker able to exploit vulnerabilities in Qubes OS or Xen-based bare metal virtualization (likely in combination with other vulnerabilities, e.g., in a viewer application) may be able to exfiltrate information directly to the Internet. Qubes closely `tracks <https://www.qubes-os.org/security/xsa/>`__ any security vulnerabilities that may impact it, and the automatic update mechanism helps to ensure that, in the event of a vulnerability, every SecureDrop Workstation can be patched as quickly as possible.

For further technical detail on design rationale and mitigations, please consult our `design document <https://securedrop.org/whitepaper.pdf>`__.
