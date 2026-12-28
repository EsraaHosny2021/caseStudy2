# caseStudy2

## Part 1: Inspect firewalld Daemon State
Verify that the dynamic firewall management service is installed and operational:
## • Task 1:
1. Check if the firewalld package is installed on the target machine.
2. Inspect the service status using systemctl.
3. Start and enable the service if it is inactive.
### Commands:
1. dpkg -l | grep firewalld  
2. cat /etc/os-release
3. sudo apt update
4. sudo apt install firewalld
5. sudo systemctl enable --now firewalld
6. systemctl status firewalld
### Output:
<img width="692" height="509" alt="image" src="https://github.com/user-attachments/assets/ed3177fa-2dac-415b-a27d-6ef61498c369" />







## Part 2: Audit Firewall Trust Zones
Examine network segmentation parameters and active interface bindings:
## • Task 2:
1. Display all available pre-configured firewall zones.
2. Identify the active zone currently bound to the default network interface.
3. Inspect the active zone's detailed runtime configuration parameters.

### Commands:
1. sudo firewall-cmd --get-zones
2. sudo firewall-cmd --get-active-zones
3. ZONE=$(sudo firewall-cmd --get-default-zone)
4. sudo firewall-cmd --zone="$ZONE" --list-all
### Output:


## Part 3: Runtime Service Rule Injection
Inject temporary traffic exceptions for web services:
## • Task 3:
1. Configure firewalld to allow ingress traffic for the http service in the active zone.
2. Verify that the service appears in the live active zone rules list.
### Commands:
1. sudo firewall-cmd --add-service=http
2. sudo firewall-cmd --list-services
### Output:


## Part 4: Runtime Port Rule Injection
Configure custom application port rules:
## • Task 4:
1. Allow inbound TCP traffic explicitly on port 8080.
2. Verify that 8080/tcp is listed in the runtime firewall configurations.
### Commands:
1. sudo firewall-cmd --add-port=8080/tcp
2. sudo firewall-cmd --list-ports

### Output:


## Part 5: Ingress Rule Revocation
Remove existing service exceptions to validate policy enforcement:
## • Task 5:
1. Remove the http service exception from the live firewall configuration.
2. Verify that http traffic is no longer allowed in the active zone rules.
### Commands:
1. sudo firewall-cmd --remove-service=http
2. sudo firewall-cmd --list-services

### Output:


## Part 6: Persistent Policy Configuration

Establish permanent rules that survive service reloads and system reboots:
## • Task 6:
1. Permanently add the https service to the active zone configuration.
2. Execute a firewall reload operation to push disk configurations to the live runtime engine.
3. Verify that the https service remains active in the reloaded configuration.
### Commands:
1. sudo firewall-cmd --permanent --add-service=https
2. sudo firewall-cmd --reload
3. sudo firewall-cmd --list-services

### Output:


## Part 7: RHEL Administration Practice
Execute the lifecycle workflow on a Red Hat Enterprise Linux system:
1. Verify the active zone configuration on the RHEL node.
2. Manage service exceptions (http, https) and custom ports (8080/tcp).
3. Apply permanent modifications and reload rules to verify persistence.
### Commands:
1. rpm -q firewalld
2. sudo systemctl status firewalld
3. ZONE=$(sudo firewall-cmd --get-default-zone)
4. sudo firewall-cmd --zone="$ZONE" --list-all
5. sudo firewall-cmd --permanent --zone="$ZONE" --add-service=http
6. sudo firewall-cmd --permanent --zone="$ZONE" --add-service=https
7. sudo firewall-cmd --permanent --zone="$ZONE" --add-port=8080/tcp
8. sudo firewall-cmd --reload
9. sudo firewall-cmd --zone="$ZONE" --list-all

### Output:








## Part 8: Ubuntu Administration Practice
Deploy and manage firewalld on an Ubuntu Linux system:
1. Install firewalld using apt and ensure default firewalls (e.g., ufw) are disabled to prevent rule 
conflicts.
2. Start and enable the firewalld service daemon.
3. Validate zone structures, append services/ports, revoke rules, and enforce permanent 
configurations.

### Commands:
1. sudo apt update
2. sudo ufw disable
3. sudo apt install -y firewalld
4. sudo systemctl enable --now firewalld
5. sudo firewall-cmd --get-active-zones
6. sudo firewall-cmd --add-service=http
7. sudo firewall-cmd --remove-service=http
8. sudo firewall-cmd --permanent --add-port=8080/tcp
9. sudo firewall-cmd --reload
10. sudo firewall-cmd --list-all










### Output:




## Final Challenge: Complete Web Tier Perimeter Hardening
Build and verify the final production web server firewall baseline:
1. Target Policy State:
o Allowed Services: ssh, http, https
o Allowed Ports: 8080/tcp
2. Execution Steps:
o Apply all required rule additions permanently to the active zone.
o Reload the firewalld engine.
3. Verification & Audit:
o Audit the active zone details.
o Confirm that all three services (ssh, http, https) are present.
o Confirm that port 8080/tcp is explicitly allowed.
o Perform a final service reload and verify that the active state matches the intended 
baseline.
### Commands:
1. ZONE=$(sudo firewall-cmd --get-default-zone)
2. sudo firewall-cmd --permanent --zone="$ZONE" --add-service=ssh
3. sudo firewall-cmd --permanent --zone="$ZONE" --add-service=http
4. sudo firewall-cmd --permanent --zone="$ZONE" --add-service=https
5. sudo firewall-cmd --permanent --zone="$ZONE" --add-port=8080/tcp
6. sudo firewall-cmd --reload
7. sudo firewall-cmd --zone="$ZONE" --list-all
8. sudo firewall-cmd --zone="$ZONE" --query-service=ssh
9. sudo firewall-cmd --zone="$ZONE" --query-service=http
10. sudo firewall-cmd --zone="$ZONE" --query-service=https
11. sudo firewall-cmd --zone="$ZONE" --query-port=8080/tcp
12. sudo firewall-cmd --reload
13. sudo firewall-cmd --zone="$ZONE" --list-services
14. sudo firewall-cmd --zone="$ZONE" --list-ports

### Output:






