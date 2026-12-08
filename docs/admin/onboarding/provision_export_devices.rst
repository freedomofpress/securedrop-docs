Provision USB Export Devices
=================================

SecureDrop supports the export of submitted files and conversation transcripts from the :ref:`SecureDrop Inbox<glossary_securedrop_inbox>` to a LUKS- or VeraCrypt-encrypted USB flash drive, referred to as an :ref:`Export Device<glossary_export_device>`.

.. _luks_encrypted_drive:

Creating a LUKS-encrypted drive
-------------------------------

.. note:: LUKS-encrypted drives can only be used with Linux-based systems such as Ubuntu or Tails. For compatibility with macOS and Windows systems, use VeraCrypt.

In order to provision a LUKS-encrypted Export Device, you will need a fresh USB flash drive and either an Admin, Journalist, or Combined Workstation.

1. First, boot the Workstation and log in to Qubes. 
2. Next, open the Disks utility in the respective qube:
    - On an Admin or Combined Workstation: |qubes_menu| **▸** |faves_menu| **▸ sd-admin-usb Disks**
    - On a Journalist Workstation: |qubes_menu| **▸** |blue_qube| **▸ sd-devices ▸ Disks**

3. Connect the fresh USB flash drive and open the Qubes Devices Widget. Find your newly inserted USB flash drive under **USB Storage** at the bottom of the list (indicated by the word **new** in blue). Attach it to the **sd-admin-usb** or **sd-devices** depending on which type of Workstation you are using.

.. warning:: The formatting operation will wipe any data on an existing partition. Make sure that you select the correct device!

4. The USB drive should appear in the list of devices in Disks, likely identified as a **Generic Flash Disk**. Select it.

5. Click the interlocking gear icon under the drive volumes schematic in the right-hand panel and choose **Format Partition...**.

6. In the Format Volume dialog, enter "Transfer" for **Volume Name:** and select **Type: Internal disk for use with Linux systems only (Ext4)**, with the **Password protect volume (LUKS)** option enabled.

7. Then, click **Next**. You will be prompted to set a password. This password should be strong - a 6-word passphrase is highly recommended. 

9. Once the password is set, click **Format**, then when prompted, click **Format** again. The formatting process should take only a few seconds.

10. Once formatting is complete, you will need to provide the Export Device and its decryption password to the Journalist who will be using it. Make sure that they store it and its password securely, for example in their KeePassXC database in the ``sd-journalist-vault`` qube on their Journalist Workstation.

Creating a VeraCrypt-encrypted drive
------------------------------------

.. TODO Remove the following warning once securedrop-docs#599 and
   veracrypt/VeraCrypt#1422 are resolved.

.. warning::

   If you plan to use your Export Device with computers running macOS 15 ("Sequoia") or later, you must also perform the VeraCrypt setup on that version of macOS.

1. If it isn't already done, download and install the `VeraCrypt software <https://www.veracrypt.fr/en/Home.html>`_.
2. Start VeraCrypt from your computer's application or software interface.
3. Click **Create Volume**.
4. Select **Encrypt a non-system partition/drive** and click **Next**.
5. Select **Standard VeraCrypt volume** and click **Next**
6. Connect your fresh USB flash drive and click **Select Device...** to select it.
    - You may see a warning that says "We strongly recommend that inexperienced users create a VeraCrypt file container on the selected device/partition, instead of attempting to encrypt the entire device/partition." We disagree with this recommendation, so click **Yes**. 
    - Click **Next** to advance.

.. warning:: The formatting operation will wipe any data on an existing partition. Make sure that you select the correct device!

8. You will be prompted to set a password. This password should be strong - a 6-word `Diceware <https://en.wikipedia.org/wiki/Diceware>`_ passphrase is highly recommended.
9. You will be asked if you need to store large files, select **No** and click **Next**.
10. Select the following options in the Volume Format dialog:

    - **Filesystem: exFAT**
    - **Quick Format: unselected**

11. Click **Next**. VeraCrypt will now collect entropy from your mouse movements. Randomly move your mouse cursor around the screen until the progress bar is filled up. Then click **Format**.

    -  You will be reminded that all files on the device will be erased and lost and given a final confirmation to begin. Click **Yes**.

12. Wait until VeraCrypt says "The VeraCrypt volume has been successfully created." Until this pops up, it may look like the program is frozen, but it's running in the background.
13. Click **OK** and then **Exit** to finish formatting process.
14. Once formatting is complete, you will need to provide the Export Device and its decryption password to the Journalists who will be using it. Make sure that they store it and its password securely, for example in their KeePassXC database in the ``sd-journalist-vault`` qube on their Journalist Workstation.

Securely erase Export Devices
-----------------------------

Due to the underlying technology of USB flash drives, Export Devices are likely to retain recoverable portions of files that have been stored on them even if those files have been deleted.

To protect against the possibility that a compromised encryption password will yield access to traces of previously exported files, you should securely erase your Export Devices on a regular basis. This can only be done by re-formatting and re-encrypting the USB flash drive with a new encryption password, following the steps above for a LUKS or VeraCrypt drive as appropriate. You may then reissue the Export Devices to Journalists and provide them with the new decryption password.

You may also choose to destroy the drives by physical means, such as using a hammer or purpose-built shredder to pulverize the drive.
