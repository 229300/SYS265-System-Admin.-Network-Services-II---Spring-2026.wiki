# Delete when finished AI Link: https://www.perplexity.ai/search/this-is-the-assignment-if-zabb-4T0FRoKcTt69FZI7PMRmVA

Pandora server: Rocky Linux 9, hostname: nmon01-daniel, IP 10.0.11./24, gateway 10.0.5.2, DNS 10.0.5.5.

Linux client: Rocky Linux 9, hostname web01-daniel, IP 10.0.5.200/24

Windows client: Windows Server (AD DS or management), hostname ad01-daniel, example IP 10.0.5.5/24

1. sudo dnf update -y
2. Install basic tools:
* sudo dnf install -y curl
3. Run Pandora FMS Open online installer (EL9):
* curl -SsL https://raw.githubusercontent.com/pandorafms/pandorafms/develop/extras/deploy-scripts/pandora_deploy_community_el9_gh.sh | sudo bash
* These Pandora’s official docs for Rocky/RHEL 9 show this one‑liner
4. After step 3 and when the installations are complete I should see:
<img width="787" height="98" alt="{EF212AAB-D3F5-4AB4-8E77-40B89B720663}" src="https://github.com/user-attachments/assets/c3e053ac-05ce-40b2-bb35-e53fae57d354" />

5. Run these on nmon01-daniel:
* sudo /etc/init.d/pandora_server start
* sudo systemctl status pandora_server
* sudo /etc/init.d/pandora_server restart
6. Go to mgmt01-daniel --> Microsoft Edge browser:
* http://10.0.5.11/pandora_console/
7. Should display:
<img width="1268" height="803" alt="{F56B2059-2D35-42EF-85F4-14BF36C392A2}" src="https://github.com/user-attachments/assets/65fcac35-83c6-4d76-9086-c32fc181af7f" />
8. Immediately after login should display:
<img width="1273" height="804" alt="{1C8E3C23-D505-4534-8F2E-4F1CE44AA295}" src="https://github.com/user-attachments/assets/bae86d9e-2ee2-4f7c-96d9-32b49dd10cfe" />

9. After successfully logging into http://10.0.5.11/pandora_console/ from my mgmt01-daniel VM, I navigate to my web01-daniel VM.
10. On web01-daniel-
* sudo dnf install -y curl 
* sudo dnf update -y
11. Change to the **tmp** directory then Download and install the Pandora Linux agent for Rocky 9
* cd /tmp
curl -O https://packages.pandorafms.com/RHEL/9/x86_64/pandorafms_agent_linux-7.0NG.784611.x86_64.rpm
* Should look like:
<img width="1478" height="173" alt="image" src="https://github.com/user-attachments/assets/646cd03c-9431-4a06-a927-5b91569ec792" />

# 12. This was the next command but i ran into an issue
* sudo dnf localinstall -y pandorafms_agent_linux-7.0NG.784611.x86_64.rpm
13. For Rocky 9, use the command shown in the current Pandora agent docs for RHEL/Rocky 9 
##### make sure with this command i use 'el9' not e'1'9
* sudo dnf install -y https://packages.pandorafms.com/pandorafms/latest/pandorafms_one_agent_linux_bin-latest.el9.x86_64.rpm
* Should look like:

<img width="1731" height="789" alt="image" src="https://github.com/user-attachments/assets/b856b6b8-bf60-41bd-89af-645ae821d652" />

14. After it installs, continue with:
* After it installs, continue with:

