# SIEM-Lab---Opnsense-Firewall-Setup-Patrt-3
In this project I will be configuring opnsense to have web filtering and proxy configuration. The scenario is I am an agent for Morgan Maxwell and a agent has approached me and said employees have been spending time on social media pages instead of working. I will configure the firewall to restrict and prevent employees from accessing them. Therefore, I will remove the suricata rules and replace them with zenarmor.

First we have to download os-sensei, os-sunnyvalley, and os-sensei-updater to make sure that the lab works correctly. Then we have to remove the custome rule that we implemented and replace it with zenarmor.

<img width="976" height="667" alt="image" src="https://github.com/user-attachments/assets/e01f1fac-1419-4623-8c9f-2bf18af97dc9" />

Next we go through the zenarmor wizard to setup zenarmor. We must configure it to work with LAN and set it to routed mode with a native netmap driver.

<img width="967" height="656" alt="image" src="https://github.com/user-attachments/assets/48a381d1-076d-4fe1-8547-5b089bd9830d" />

