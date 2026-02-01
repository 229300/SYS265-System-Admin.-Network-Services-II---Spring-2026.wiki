# Delete when finished AI Link: https://www.perplexity.ai/search/this-is-the-assignment-if-zabb-4T0FRoKcTt69FZI7PMRmVA

Pandora server: Rocky Linux 9, hostname: nmon01-daniel, IP 10.0.11./24, gateway 10.0.5.2, DNS 10.0.5.5.

Linux client: Rocky Linux 9, hostname web01-daniel, IP 10.0.5.200/24

Windows client: Windows Server (AD DS or management), hostname mgmt01-daniel, IP 10.0.5.10/24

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

14. After it installs, continue with making a backup of the .conf file:
* sudo cp /etc/pandora/pandora_agent.conf /etc/pandora/pandora_agent.conf.bak
* sudo nano /etc/pandora/pandora_agent.conf

15. Set the following information:
* server_ip 10.0.5.11
* agent_name web01-daniel
* Should look like: 
<img width="1359" height="958" alt="image" src="https://github.com/user-attachments/assets/752875d8-4478-4ec1-b083-8a8f2492ba6f" />

16. Now:
* sudo systemctl enable --now pandora_agent_daemon
* sudo systemctl status pandora_agent_daemon

# 17. The enable command didn't work: Workaround time-
18. Check what Pandora packages are installed
* rpm -qa | grep pandora
* Displays: 
<img width="610" height="66" alt="image" src="https://github.com/user-attachments/assets/152220ba-e95b-4262-95a2-9508a9c58dae" />

19. Check for any Pandora services
* sudo systemctl list-unit-files | grep pandora
* Displays: 
<img width="834" height="63" alt="image" src="https://github.com/user-attachments/assets/3dcc0180-adb9-4f50-90eb-256de772baf0" />

20. Start the service using the correct name: **pandora_agent_daemon.service**
* sudo systemctl start pandora_agent_daemon.service
* sudo systemctl status pandora_agent_daemon.service

21. Make sure the process is running:
* ps aux | grep pandora_agent
* Displays: 
<img width="1094" height="109" alt="image" src="https://github.com/user-attachments/assets/cdf8a760-d9df-40b4-8233-ff1ba0f59e15" />

22. Restart the service then start it again in case:
* sudo systemctl restart pandora_agent_daemon.service
* sudo systemctl start pandora_agent_daemon.service

23. Wait 5-10 minutes navigate to http://10.0.5.11/pandora_console/
* Reload (F5) until I see web01-daniel
* Looks like:
<img width="1722" height="1079" alt="image" src="https://github.com/user-attachments/assets/afc8950c-8233-474b-a79a-da8b1d1a8528" />

23. web01-daniel has been successfully added to the Pandora service
24. Now it's time to add mgmt01-daniel
25. Navigate to:
* https://sourceforge.net/projects/pandora/files/Pandora%20FMS%207.0NG/Windows/
* Looks like: 
<img width="807" height="846" alt="image" src="https://github.com/user-attachments/assets/ad134196-68af-4cdb-a27c-f94681160f01" />
26. Download the latest:
* pandorafms_agent_windows-7.0NG.x64.exe (or similar)
* Page looks like:
<img width="1411" height="885" alt="image" src="https://github.com/user-attachments/assets/7f3c91e4-208b-4e15-86ed-01fd61f7c202" />
* <img width="778" height="383" alt="image" src="https://github.com/user-attachments/assets/9fd0d9eb-c286-4995-b9d2-028789fb6276" />

27. Before saving to Desktop:
* Navigate to downloads, press the 3 dots next to it
* Select Keep
* <img width="400" height="671" alt="image" src="https://github.com/user-attachments/assets/af1ee565-ef19-4016-94d4-c80490f1efce" />


28. Save to Desktop
* <img width="874" height="504" alt="image" src="https://github.com/user-attachments/assets/be07b8d4-381b-43b4-af4d-a24e3fcb8c69" />

29. Run the Agent as **Administrator**
* <img width="869" height="658" alt="image" src="https://github.com/user-attachments/assets/48e7ec80-5668-410d-a5c7-b4c9e94b74a3" />

30. Before Install Choose Desktop as Location
* <img width="554" height="430" alt="image" src="https://github.com/user-attachments/assets/58576a04-abb4-4d51-b01b-1dc274a6f749" />

31. Pandora FMS Agent for Windows Configuration:
* <img width="554" height="429" alt="image" src="https://github.com/user-attachments/assets/6c8b918d-aed2-496e-9798-e3537d8f4f38" />
* Leave the Group Password blank
* Pop-up received: <img width="550" height="431" alt="image" src="https://github.com/user-attachments/assets/01daba58-7493-4c76-9c45-3f6a996f1d73" />

32. Do not enable hardening monitoring or basic security monitoring:
* <img width="552" height="429" alt="image" src="https://github.com/user-attachments/assets/70a44546-b450-4665-b498-81f51b9d7d4e" />

33. Do NOT change the default Temporal min: 2
34. Click Finish and run when complete
35. Make sure Service is running:
* In Windows Search type: **services.msc**
* Looks like: <img width="892" height="656" alt="image" src="https://github.com/user-attachments/assets/c59394b2-2d3f-4694-8b76-276c6a4c4daa" />

36. Navigate to http://10.0.5.11/pandora_console/
* Wait a bit and reload until you see mgmt01-daniel

# 37. The last step didn't work, workaround time-
38. Navigate to File Explorer --> Desktop --> Locate pandora_agent.conf --> Open with Notepad
39. Add mgmt01-daniel next to agent_name:
* Looks like: <img width="1049" height="598" alt="image" src="https://github.com/user-attachments/assets/d67020bb-8d2c-4264-96a4-15a546fb8864" />

40.  Find out how to add the server IP (10.0.5.11)
* Looks like: <img width="1047" height="600" alt="image" src="https://github.com/user-attachments/assets/c7ed1a36-ed67-40fd-abdf-cd5b0852fc4b" />

41. Save the file and restart the service:
* <img width="706" height="523" alt="image" src="https://github.com/user-attachments/assets/8160780e-7227-4817-afbf-2cc4ca491d04" />

* Windows Search → services.msc → Pandora FMS Agent → Restart:
* Looks like: <img width="893" height="658" alt="image" src="https://github.com/user-attachments/assets/cc41021a-19f4-4516-85b6-6c0965626785" />

* Wait 2-5 min → check http://10.0.5.11/pandora_console/ → Agents

42. 2 VMs successfully shown on Pandora FMS:
* Looks like: <img width="1413" height="885" alt="image" src="https://github.com/user-attachments/assets/5dc8d9b1-c98d-4e04-806e-d45b1a6f1a75" />




