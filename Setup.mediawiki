== Linux VM ==
* Create an Azure VM
* Open port 22 on Azure firewall
* Harden OS
* Create Linux users

=== Disable Linux Firewall ===
* [ ] TBD [http://jira.nete.com/browse/PAR-496 PAR-496 Evaluate a need in firewalling]
* ''Azure can do firewalling via Azure NSG so we don't need <code>firewalld</code> nor <code>iptables</code> firewalls. The hardening script enables <code>iptables</code>/<code>ip6tables</code>, but doesn't do anything with <code>firewalld</code>.''
* Stop and disable Linux <code>firewalld</code> service:
```Bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```
* If the project decides to enforce tunneling, Azure firewall (Azure dashboard > [https://portal.azure.com/#resource/subscriptions/c4070ca9-0340-45a8-8037-8b1c47aff36f/resourceGroups/PARDI/providers/Microsoft.Network/networkSecurityGroups/pardidev/overview Network security group] should be used.

=== Azure CLI ===
* [ ] TBD
```Bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[azure-cli]\nname=Azure CLI\nbaseurl=https://packages.microsoft.com/yumrepos/azure-cli\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/azure-cli.repo'
yum check-update
sudo yum install -y azure-cli
```
* Reference: [https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest Azure CLI]

=== Azure Linux Diagnostic Extension ===
* [ ] TBD
* [ ] TBD resolve. The procedure below adds Guest metrics to Azure metrics, but metric values are not getting populated.
Execute the following script under <code>sudo</code>:
```Bash
#!/usr/bin/env bash
set -xe
set -o pipefail

# Set your Azure VM diagnostic parameters correctly below
resource_group=PARDI
linux_vm=$(hostname)
diagnostic_storage_account=pardidiag569
azure_subscription_id=c4070ca9-0340-45a8-8037-8b1c47aff36f

# Should login to Azure first before anything else
az login

# Select the subscription containing the storage account
az account set --subscription ${azure_subscription_id}

# Download the sample Public settings. (You could also use curl or any web browser)
wget https://raw.githubusercontent.com/Azure/azure-linux-extensions/master/Diagnostic/tests/lad_2_3_compatible_portal_pub_settings.json -O portal_public_settings.json

# Build the VM resource ID. Replace storage account name and resource ID in the public settings.
my_vm_resource_id=$(az vm show -g $resource_group -n $linux_vm --query "id" -o tsv)
sed -i "s#__DIAGNOSTIC_STORAGE_ACCOUNT__#$diagnostic_storage_account#g" portal_public_settings.json
sed -i "s#__VM_RESOURCE_ID__#$my_vm_resource_id#g" portal_public_settings.json

# Build the protected settings (storage account SAS token)
my_diagnostic_storage_account_sastoken=$(az storage account generate-sas --account-name $diagnostic_storage_account \
  --expiry 9999-12-31T23:59Z --permissions wlacu --resource-types co --services bt -o tsv)
my_lad_protected_settings="{'storageAccountName': '$diagnostic_storage_account', 'storageAccountSasToken': '$my_diagnostic_storage_account_sastoken'}"

# Finally, tell Azure to install and enable the extension
az vm extension set --publisher Microsoft.Azure.Diagnostics --name LinuxDiagnostic --version 3.0 \
   --resource-group $resource_group --vm-name $linux_vm --protected-settings "${my_lad_protected_settings}" \
   --settings portal_public_settings.json
```
* Reference: [https://docs.microsoft.com/en-us/azure/virtual-machines/linux/diagnostic-extension Use Linux Diagnostic Extension to monitor metrics and logs]

== Utilities ==
* GNU Parallel: <code>>sudo yum install -y parallel</code>

== ClamAV ==
```Bash
sudo yum install -y epel-release
sudo yum install -y clamav-server clamav-data clamav-update clamav-filesystem clamav clamav-scanner-systemd clamav-devel clamav-lib clamav-server-systemd
sudo setsebool -P antivirus_can_scan_system 1
sudo setsebool -P clamd_use_jit 1
sudo sed -i -e "s/^Example/#Example/" /etc/clamd.d/scan.conf
sudo cp /etc/clamd.d/scan.conf /etc/clamd.d/scan.conf.backup
sudo sed -i -e "s/#LocalSocket /LocalSocket /" /etc/clamd.d/scan.conf
sudo cp /etc/freshclam.conf /etc/freshclam.conf.backup
sudo sed -i -e "s/^Example/#Example/" /etc/freshclam.conf
sudo freshclam
sudo bash -c "cat >/usr/lib/systemd/system/freshclam.service <<EOF
[Unit]
Description = freshclam scanner
After = network.target
[Service]
Type = forking
ExecStart = /usr/bin/freshclam -d -c 2
Restart = on-failure
PrivateTmp = true
[Install]
WantedBy=multi-user.target
EOF
"
sudo systemctl start freshclam
sudo systemctl enable freshclam
sudo systemctl start clamd@scan
sudo systemctl enable clamd@scan
```

This sets up:
# ClamAV services
# Periodic DB updates
#* [ ] TODO. Check on that. There were root emails with warning messages.
# Disabled on-access scan

To scan files periodically, create a Jenkins jobs, running e.g. <code>sudo clamscan -i -r /home /pardidata1</code>. This jobs would fail with exit code 1 on any infected files found. Running it under root should ensure no access errors, which trigger exit code 2.

For more info, see [https://hostpresto.com/community/tutorials/how-to-install-clamav-on-centos-7/ How to Install ClamAV on CentOS 7].

== Postgres ==
* Install Postgress per [https://github.com/NETESOLUTIONS/tech/wiki/Database-Recipes#Linux_Installation Database Recipes]
* Set up system user: <code>pardi_admin</code>
** Trust access for local / tunnel connections in <code>/var/lib/pgsql/9.6/data/pg_hba.conf</code>:
*** <code>host all pardi_admin ::1/128 trust</code>
* Configure Postgres parameters:
** <code>ALTER SYSTEM SET max_locks_per_transaction = 128;</code>
** Restart Postgres: <code>>sudo systemctl restart postgresql-9.6</code>

=== Default client parameters ===
* <code>/etc/profile.d/postgres_defaults.sh</code>:
```Bash
export PGDATA=/var/lib/pgsql/9.6/data
export PGDATABASE=pardi
```
:* ''This makes scripts (which mostly connect to Postgres on the same server) less verbose and more portable between systems. It'd also help a lot if connection parameters ever need to change.''
:* Users can override these defaults via command line, particularly to connect under their own accounts, e.g <code>>psql -U dk</code>.
* For Jenkins-executed local scripts these could be set on the fly in Manage Jenkins > Configure System > Global properties > Environment variables.

== Python ==
* Install [https://docs.anaconda.com/anaconda/install/linux.html Anaconda2 distribution]
* Install modules:
** <code>>sudo /anaconda2/bin/pip install psycopg2</code>
** <code>>sudo /anaconda2/bin/pip install cx_Oracle</code>
*** (Dev, Prod, Prod Reporting) Download and install [http://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html Oracle instant client (Basic Lite) RPM]. Set <code>LD_LIBRARY_PATH=:/usr/lib/oracle/12.1/client64/lib</code> in the environment. For Jenkins, this needs to be done in Manage Jenkins > Configure System > Global properties > Environment variables.
**** [ ] TODO. How is it actually configured in Prod and Prod Reporting?
** <code>>sudo /anaconda2/bin/pip install lxml</code>

== Jenkins ==
* Install Jenkins per [https://github.com/NETESOLUTIONS/tech/wiki/Build-and-Deployment-Recipes#Installation-2 Jenkins recipes] 
** Move Jenkins user to the main <code>pardicore</code> group: <code>sudo usermod -g pardicore jenkins</code>
* Configure Jenkins per [https://github.com/NETESOLUTIONS/tech/wiki/Build-and-Deployment-Recipes#Jenkins Jenkins recipes]
** Naming Strategy 
*** Pattern = <code>(CG|CT|Derwent|USPTO|FDA|NLM|PIE|SPIRES|WoS|PARDI)+(-[A-Za-z0-9]+)?-(Dev|Prod|NoEnv)(-[A-Za-z0-9]+)+</code>
*** Description = <code>The job name must conform to the following convention: "A job name must conform to the following convention: "{module: CG|CT|Derwent|USPTO|FDA|NLM|PIE|SPIRES|WoS. If none of the above, use PARDI}[-{branch}]{-target environment: Dev or Prod. Gateway and Reporting servers are part of Prod. If none of the above, use NoEnv}-{do something}[-{option 1}][-{option 2}]". Examples: "SPIRES-Dev-generate-citations", "CG-mybranch-Prod-Gateway-download-data". Each word component consists of alphanumerics only. This name pattern can be changed in Configure System.</code>
*** force existing = on
* Create an integration in [https://neteteam.slack.com/apps/A0F7VRFKN-jenkins-ci NETE Slack] for <code>#pardi-notifications</code>

=== Jenkins jobs ===
* Create Jenkins jobs
* Use Slack integration tokens from the integration created in Slack