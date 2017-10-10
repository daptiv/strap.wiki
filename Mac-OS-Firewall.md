Mac OS Firewall
===============
You may find that you are unable to reach resources from your guest VMs that are hosted on your host machine.  This can be caused by firewall rules blocking access to nginx.  Verify that your firewall is configured properly:

1. Open System Preferences
[[/images/mac-firewall/system-preferences.png]]
2. Select Security & Privacy
3. Select the Firewall tab
[[/images/mac-firewall/system-preferences-firewall.png]]
4. Click the lock to make changes
5. Make sure your firewall is enabled

    This is a security best-practice.  Do not disable it!

6. After granting access, select the Firewall Options... button.
7. Make sure that nginx, node, etc., are set to Allow incoming connections (there should be a green dot next to them)
[[/images/mac-firewall/system-preferences-firewall-rules.png]]
