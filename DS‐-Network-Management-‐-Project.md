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
5. 

