# WAZUH

## INSTALLATION

### Download

- **Download** the `.OVA` file from : `https://packages.wazuh.com/4.x/vm/wazuh-4.7.3.ova`

### Import

- After Downloading : 

  - Click on the `.OVA` to install in the Virtual Machine.
  - Once Clicked, it'll ask to **Open With**, Select the Required Virtual Machine.
  - Start Importing it in the Virtual Machine.

### Start Wazuh

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/ae0b204d-2b99-42a5-8dcd-eec864a1fee2)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/c476c7e4-5577-4a5a-a637-66eeb10a62dd)

> Login using the given Credentials

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/bcffcab2-a7a5-492d-8dd8-58a810688dec)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/31fe7550-e6f6-4fb9-a46f-99d3244948d1)

> Click **Enter** and Terminal Starts

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/83bf8a60-1b3d-4022-8bb9-6fe941c7c7bd)

#### Verify Wazuh Indexer 

- We have to Verify whether the Wazuh Indexer is working or not.

  - Command : `systemctl status wazuh-indexer`

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/14b5d66a-06cc-4631-b298-b5b9da153cbb)

> ACTIVE

#### Verify Wazuh Dashboard

- Command : `systemctl status wazuh-dashboard`

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/3cd37c3c-dd39-4176-93ec-d1da269bbe7a)

> ACTIVE

#### Verify Wazuh Manager

- Command : `systemctl status wazuh-manager`

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/273b1b8a-99d3-4a81-ae7c-b3cbfc5cab6e)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/ff4a7ceb-1a16-4698-aa26-ce12912582cf)

> ACTIVE

### `ossec.conf` File

- Make some changes in the file : `/var/ossec/etc/ossec.conf`

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/9d8d8dc6-df2b-45c9-a8d9-3b71502a796e)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/2c8279d4-7610-43d5-9f3c-1263c48421d0)


### Checking Wazuh Dashboard

![Screenshot 2024-04-03 230902](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/4999950e-7142-4540-acb4-4f7481ad5a37)

## AGENT

### Victim Machine: Environment Setup of AGENT in `Kali Linux`

![Screenshot 2024-04-04 093735](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/2155ded0-1304-4039-b10e-6b7add969299)

![Screenshot 2024-04-04 093755](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/c118a390-8069-45e8-a6f5-a058d82770c8)

![Screenshot 2024-04-04 093806](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/8ea33feb-ce10-406e-ac2a-affb7a5702d9)

> START WAZUH AGENT

![Screenshot 2024-04-04 093843](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/24a34183-7e6d-442c-9ea9-be2c9394e0b7)

![Screenshot 2024-04-04 093857](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/566d65ad-8c90-4b81-b4f1-f71e72cc166b)

![Screenshot 2024-04-04 093910](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/728af35a-b2cb-41d4-ba94-a58966439117)

> WAZUH MANAGER

![Screenshot 2024-04-04 094047](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/6a897a29-35ba-464c-b979-8781da2af7d4)

![Screenshot 2024-04-04 094101](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/b23f189b-e05f-438d-a0a5-6df993b0b96a)

![Screenshot 2024-04-04 094126](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/73d91714-24cb-4c41-aff0-e9e066ad4cde)

![Screenshot 2024-04-04 094309](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/56de6b3f-0a2c-4b02-9489-07651b104dc2)

## Installing the vulnerable version of XZ

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/2df1b276-bbd6-4103-8a3f-7564e1e4b7fb)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/530db078-183f-4467-83d1-5dd096f73731)

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/3d246ae3-29bb-4e55-b309-8334614b9318)

## Victim Machine: Environment Setup of AGENT in Windows

- Download from : `https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html.`

![image](https://github.com/NANDITHA90/CYBER-LAB-7/assets/85455463/10a531ce-f54d-46df-98d8-136831dfb38d)


***




















































 
