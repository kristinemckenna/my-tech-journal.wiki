# Summary:

In this lab we focused on configuring a Windows Server 2019 virtual machine to provide domain name and active directory services for a network. We also set up DNS and Active Directory Domain Services (ADDS) on the server, created domain users, and joined a workstation to the domain.

# Commands:

### nslookup: Perform DNS queries
- nslookup 10.0.5.2
- nslookup fw01-yourname
- nslookup yourname.local

### whoami: Display current user information
### Hostname: Display workstation name




# Steps/Reminders:

### Prerequisites Check:

- Ensure completion of Lab01.
- Confirm successful ping from WKS01 to champlain.edu via fw01 at 10.0.5.2.

### Server 2019 Configuration:

- Adjust network adapter settings for ad01 VM.
- Start the VM and configure it using default settings, except:
- Product Key: Set to be done later.
- Administrator Password: Choose a strong password.

### Configure Host and Network settings:

- Set IP Address to 10.0.5.5, Netmask to 255.255.255.0, and Gateway to 10.0.5.2.
- Set DNS to 10.0.5.2.
- Set Time to UTC-5:00 Eastern Time (US & Canada).
- Computer name should be ad01-yourname.
- Reboot the server.

### Check Networking:

- Use command prompt or PowerShell to verify hostname and external connectivity.

### Installing the ADDS Role:

- Open Server Manager.
- Go to Manage -> Add Roles and Features.
- Select Active Directory Domain Services and Add Features.
- Proceed with installation, selecting default options.
- Restart the server when prompted.

### Promotion:

- After installation, select the link to promote the server to a domain controller.
- Choose to create a new forest, naming it yourname.local.
- Enter a Directory Services Restore Mode (DSRM) password.
- Ignore DNS error related to .local TLD.
- Complete the installation process, which may include a reboot.

### DNS Configuration:

- Verify that DNS server points to 127.0.0.1 and forwards queries to fw01.
- Add a DNS record for fw01.yourname.local pointing to 10.0.5.2.

### Creating DNS Records:

- Open DNS Manager.
- Navigate to Forward Lookup Zone -> yourname.local.
- Add a new Host (A) record for fw01 with associated (PTR) record.

### Reverse DNS Configuration:

- Create a reverse primary lookup zone for 10.0.5.0/24 network.
- Add PTR records for fw01 and ad01.

### Creating Named Domain Users:

- Open Active Directory Users and Computers on ad01.
- Add a new user (e.g., first.lastname-adm) as a Domain Administrator.
- Add another user (e.g., first.lastname) as a non-privileged user.

### Preparing Workstation (wks01):

- Set DNS on wks01 to 10.0.5.5 (ad01's address).

### Joining Workstation to Domain:

- Change wks01's hostname to wks01-yourname if needed.
- Join wks01 to the domain yourname.local using the created domain administrator credentials.
- Restart wks01.

### Deliverables:

- Provide screenshots showing:
- Successful domain join of WKS01.
- Newly added domain users on AD01.
- Verify login to wks01 using domain user credentials.
- Provide screenshots of the following commands executed on wks01:
- nslookup 10.0.5.2
- nslookup fw01-yourname
- nslookup yourname.local
- whoami
- Hostname.





