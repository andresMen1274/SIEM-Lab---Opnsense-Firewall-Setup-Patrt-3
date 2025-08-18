# SIEM-Lab---Opnsense-Firewall-Setup-Patrt-3
In this project I will be configuring opnsense to have web filtering and proxy configuration. The scenario is I am an agent for Morgan Maxwell and a agent has approached me and said employees have been spending time on social media pages instead of working. I will configure the firewall to restrict and prevent employees from accessing them. Therefore, I will remove the suricata rules and replace them with zenarmor.

First we have to download os-sensei, os-sunnyvalley, and os-sensei-updater to make sure that the lab works correctly. Then we have to remove the custome rule that we implemented and replace it with zenarmor.

<img width="976" height="667" alt="image" src="https://github.com/user-attachments/assets/e01f1fac-1419-4623-8c9f-2bf18af97dc9" />

Next we go through the zenarmor wizard to setup zenarmor. We must configure it to work with LAN and set it to routed mode with a native netmap driver.

<img width="966" height="663" alt="image" src="https://github.com/user-attachments/assets/1ce6e604-12b8-4b0f-85e5-65639f665545" />

After the wizard has been setup then we can check if the wall if working properly.

<img width="968" height="663" alt="image" src="https://github.com/user-attachments/assets/9dac9b47-c325-4457-9f16-d6614c495af4" />

Then it just works! This concludes the next part of the opnsense firewall configuration.
