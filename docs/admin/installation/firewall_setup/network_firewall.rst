Set up the network firewall
===========================

Now that you've set up your password manager, you can move on to setting up the network firewall. You should stay logged into the :ref:`Admin Workstation<glossary_admin_workstation>` to access the network firewall's web interface for configuration.

Unfortunately, due to the wide variety of firewalls that may be used, we do not provide specific instructions to cover every type or variation in software or hardware. However, if you have the necessary expertise, we provide the general firewall rules that can be implemented with iptables, Cisco IOS etc. We recommend that you use a firewall with at least four physical interfaces.

The documentation linked below describes the general firewall rules, and the specific configuration procedures for pfSense- and OPNSense-based firewalls. One option not covered in this guide is to build your own network firewall and install `OPNSense <https://opnsense.org/download/>`__ on it. However, for most installations, we recommend buying a dedicated firewall appliance with your firewall OS of choice pre-installed.

Please note that we no longer recommend the use of pfSense Community Edition (CE) due to changes in the frequency and scope of security updates made available there. pfSense Plus continues to receive necessary security updates on a regular basis, and is provided with the purchase of most Netgate firewalls.

We currently recommend three firewalls in our :ref:`Hardware Guide <hardware_guide>`:

* The `Netgate SG-4100 <https://shop.netgate.com/products/4100-base-pfsense>`__, a pfSense-based firewall with 6 network interfaces: 2 WAN ports and 4 LAN ports.

* The `Netgate SG-6100 <https://shop.netgate.com/products/6100-base-pfsense>`__, a pfSense-based firewall with 8 network interfaces: 4 WAN ports and 4 LAN ports.

* The `Protectli Vault 4-Port <https://protectli.com/vault-4-port/>`__ (with `coreboot <https://www.coreboot.org/>`__), an OPNSense-based open-source hardware firewall  with 4 configurable network interfaces.

.. toctree::
   :maxdepth: 1
   
   firewall_general
   firewall_opnsense
   firewall_pfsense




