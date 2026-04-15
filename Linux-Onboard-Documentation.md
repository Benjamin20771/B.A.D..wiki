<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Linux Onboard — <code>linux-onboard.sh</code></h1>
<p><strong>Language:</strong> Bash<br>
<strong>Requires:</strong> Root / sudo<br>
<strong>Supported OS:</strong> Ubuntu 20.04+, Rocky Linux 8+, CentOS, RHEL<br>
<strong>Log Output:</strong> <code>/var/log/linux-onboard.log</code></p>
<hr>
<h2>Overview</h2>
<p><code>linux-onboard.sh</code> is an interactive script that fully configures a fresh Linux machine. It auto-detects the distribution family (Debian-based or RHEL-based) and uses the correct tools for each — <code>netplan</code> vs <code>nmcli</code> for networking, <code>apt</code> vs <code>dnf</code> for packages, <code>ufw</code> vs <code>firewalld</code> for the firewall. It handles everything from network setup through user creation and SSH hardening.</p>
<hr>
<h2>How to Run</h2>
<pre><code class="language-bash">sudo bash linux-onboard.sh
</code></pre>
<p>Or fetch from GitHub and run:</p>
<pre><code class="language-bash">curl https://github.com/Benjamin20771/Scripts/main/Scripts/linux-onboard.sh
chmod +x linux-onboard.sh
sudo ./linux-onboard.sh
</code></pre>
<hr>
<h2>Section Breakdown</h2>
<h3>Color Variables and Log Setup</h3>
<pre><code class="language-bash">RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

LOGFILE="/var/log/linux-onboard.log"
</code></pre>
<p>ANSI escape codes stored as variables for color output. <code>\033[</code> is the escape sequence that tells the terminal to change color. The numbers map to specific colors: <code>0;31</code> = red, <code>0;32</code> = green, <code>1;33</code> = bold yellow, <code>0;34</code> = blue. <code>NC</code> (No Color) is <code>\033[0m</code> — the reset code that turns coloring back off after each message so subsequent output isn't also colored.</p>
<p><code>LOGFILE</code> sets the log path to <code>/var/log/linux-onboard.log</code> — the standard Linux location for system logs, which requires root to write to (another reason the script requires root).</p>
<hr>
<h3>Color Output Functions</h3>
<pre><code class="language-bash">print_info()    { echo -e "${BLUE}[INFO]${NC} $1";    log "INFO: $1";    }
print_success() { echo -e "${GREEN}[SUCCESS]${NC} $1"; log "SUCCESS: $1"; }
print_error()   { echo -e "${RED}[ERROR]${NC} $1";    log "ERROR: $1";   }
print_warning() { echo -e "${YELLOW}[WARNING]${NC} $1"; log "WARNING: $1"; }
</code></pre>
<p>Four output functions that wrap <code>echo -e</code> (which processes escape sequences) with colored prefix labels. The <code>-e</code> flag is what makes the <code>\033[</code> codes actually render as colors rather than printing literally. Each function also calls <code>log</code> so output is captured to the log file. <code>$1</code> is the first argument passed to the function — in Bash, function arguments come in as <code>$1</code>, <code>$2</code>, etc.</p>
<hr>
<h3>Logging — <code>log</code></h3>
<pre><code class="language-bash">log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOGFILE"
}
</code></pre>
<p>Formats a log entry with a timestamp and writes it to the log file. <code>date '+%Y-%m-%d %H:%M:%S'</code> generates the current timestamp in a consistent format. <code>tee -a</code> both appends to the file (<code>-a</code> flag) and writes to stdout — meaning log entries are written to the file and visible on screen simultaneously.</p>
<hr>
<h3>Root Check — <code>check_root</code></h3>
<pre><code class="language-bash">function check_root() {
    if [ "$EUID" -ne 0 ]; then
        print_error "This script must be run as root or with sudo"
        exit 1
    fi
}
</code></pre>
<p><code>$EUID</code> is the Effective User ID — a special Bash variable that holds the numeric ID of the current user. Root always has UID <code>0</code>. If <code>$EUID</code> is anything other than <code>0</code>, the script isn't running with root privileges, so it prints an error and exits with code <code>1</code> (which by convention means failure). This runs as the very first thing in <code>main()</code> before any configuration is attempted.</p>
<hr>
<h3>OS Detection — <code>detect_os</code></h3>
<pre><code class="language-bash">function detect_os() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        OS=$ID
        VERSION=$VERSION_ID
        ...
    fi
}
</code></pre>
<p><code>/etc/os-release</code> is a standard file present on virtually all modern Linux distributions that contains key-value pairs describing the OS. The <code>. /etc/os-release</code> line (dot-sourcing) loads those variables into the current shell environment, making <code>$ID</code>, <code>$VERSION_ID</code>, <code>$NAME</code>, etc. available directly.</p>
<p><code>OS=$ID</code> captures the distribution identifier (e.g. <code>ubuntu</code>, <code>rocky</code>, <code>centos</code>). A <code>case</code> statement then maps this to one of two family values:</p>
<ul>
<li><strong><code>debian</code></strong> — Ubuntu, Debian, and similar. Uses <code>apt</code>, <code>netplan</code>, <code>ufw</code>.</li>
<li><strong><code>rhel</code></strong> — Rocky, CentOS, RHEL, Fedora, and similar. Uses <code>dnf</code>, <code>nmcli</code>, <code>firewalld</code>.</li>
</ul>
<p>If the OS isn't recognized, it defaults to <code>debian</code> and prints a warning. This means the script degrades gracefully on unknown distributions rather than failing outright.</p>
<hr>
<h3>Input Validation Functions</h3>
<h4><code>validate_ip</code></h4>
<pre><code class="language-bash">function validate_ip() {
    local ip=$1
    if [[ $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
        IFS='.' read -ra ADDR &lt;&lt;&lt; "$ip"
        for i in "${ADDR[@]}"; do
            if [ "$i" -gt 255 ]; then return 1; fi
        done
        return 0
    else
        return 1
    fi
}
</code></pre>
<p>Two-stage IPv4 validation. The <code>=~</code> operator tests the string against a regex — <code>^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$</code> matches exactly four dot-separated groups of 1–3 digits. If that passes, <code>IFS='.'</code> sets the Internal Field Separator to <code>.</code> so that <code>read -ra ADDR</code> splits the IP into an array of octets. Each octet is then checked to be <code>&lt;= 255</code>. Returns <code>0</code> (success in Bash) if valid, <code>1</code> (failure) if not.</p>
<h4><code>validate_hostname</code></h4>
<pre><code class="language-bash">function validate_hostname() {
    local hostname=$1
    if [[ $hostname =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?$ ]]; then
        return 0
    else
        return 1
    fi
}
</code></pre>
<p>Validates the hostname using a regex that enforces DNS naming rules: must start and end with a letter or number, can contain hyphens in the middle, maximum 63 characters. Rejects hostnames with spaces, underscores, or special characters.</p>
<hr>
<h3>Input Helper Functions</h3>
<h4><code>get_input</code></h4>
<pre><code class="language-bash">function get_input() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -p "$prompt: " input
        if [ -n "$input" ]; then
            eval $var_name="'$input'"
            break
        else
            print_error "Input cannot be empty."
        fi
    done
}
</code></pre>
<p>Loops until non-empty input is provided. <code>read -p</code> shows the prompt and reads the user's input into <code>$input</code>. <code>[ -n "$input" ]</code> checks that the string is non-empty. <code>eval $var_name="'$input'"</code> dynamically sets the variable named by <code>$var_name</code> to the input value — this is how the function can set different variables depending on what name is passed in (e.g. <code>get_input "Enter hostname" HOSTNAME</code> sets the <code>$HOSTNAME</code> variable).</p>
<h4><code>get_input_optional</code></h4>
<pre><code class="language-bash">function get_input_optional() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
}
</code></pre>
<p>Similar to <code>get_input</code> but accepts empty input. If the user just presses Enter and a default was provided, the default is used. Used for optional fields like secondary DNS where skipping is valid.</p>
<h4><code>get_password</code></h4>
<pre><code class="language-bash">function get_password() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -s -p "$prompt: " password; echo
        read -s -p "Confirm password: " password_confirm; echo
        if [ "$password" = "$password_confirm" ] &amp;&amp; [ -n "$password" ]; then
            eval $var_name="'$password'"
            break
        else
            print_error "Passwords do not match or are empty."
        fi
    done
}
</code></pre>
<p><code>read -s</code> suppresses character echo so the password isn't visible while typing. The <code>echo</code> after each <code>read -s</code> manually advances to a new line since the newline from pressing Enter is suppressed along with the characters. Both entries are compared — if they match and are non-empty, the password is stored in the named variable. Otherwise it loops. Passwords are stored in plain Bash variables here (unlike PowerShell's SecureString), which is a Bash limitation — they exist in memory for the session.</p>
<h4><code>get_yes_no</code></h4>
<pre><code class="language-bash">function get_yes_no() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
    if [[ "$response" =~ ^[Yy]$ ]]; then
        eval $var_name="true"
    else
        eval $var_name="false"
    fi
}
</code></pre>
<p>Prompts for yes/no, uses a default if the user presses Enter, and stores the string <code>"true"</code> or <code>"false"</code> in the named variable. The <code>=~</code> regex <code>^[Yy]$</code> matches a single <code>y</code> or <code>Y</code>. Storing as string <code>"true"</code>/<code>"false"</code> means callers can check with <code>if [ "$VAR" = "true" ]</code>.</p>
<hr>
<h3>Network Interface Detection — <code>detect_interface</code></h3>
<pre><code class="language-bash">function detect_interface() {
    local interface=$(ip route | grep default | awk '{print $5}' | head -n1)
    if [ -z "$interface" ]; then
        interface=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n1)
    fi
    echo "$interface"
}
</code></pre>
<p>First approach: <code>ip route</code> shows the routing table. The <code>default</code> route entry contains the interface name in column 5 — <code>awk '{print $5}'</code> extracts it. <code>head -n1</code> takes only the first result in case there are multiple default routes.</p>
<p>Fallback: If no default route exists (e.g. network isn't configured yet), <code>ip -o link show</code> lists all interfaces in single-line format. <code>awk -F': ' '{print $2}'</code> extracts just the interface name. <code>grep -v lo</code> filters out <code>lo</code> (the loopback interface) since that's never what we want. <code>head -n1</code> takes the first real interface.</p>
<hr>
<h3>Network Configuration — Ubuntu/Netplan — <code>configure_network_ubuntu</code></h3>
<pre><code class="language-bash">function configure_network_ubuntu() {
    local netplan_file="/etc/netplan/00-installer-config.yaml"
    
    if [ -f "$netplan_file" ]; then
        cp "$netplan_file" "${netplan_file}.backup.$(date +%Y%m%d-%H%M%S)"
    fi
    ...
    netplan apply
}
</code></pre>
<p>Ubuntu 20.04+ uses Netplan for network configuration. Netplan reads YAML files from <code>/etc/netplan/</code> and generates the underlying <code>systemd-networkd</code> or <code>NetworkManager</code> configuration.</p>
<p><strong>Backup:</strong> Before writing anything, the existing config is copied to a timestamped backup file so you can restore it if something goes wrong.</p>
<p><strong>YAML generation:</strong> A heredoc (<code>cat &gt; "$netplan_file" &lt;&lt; EOF</code>) writes the YAML configuration file. The content varies depending on DHCP vs. static and whether a secondary DNS was provided — four different heredocs handle the four combinations. The YAML structure follows Netplan's format: <code>network &gt; version &gt; ethernets &gt; [interface name] &gt; dhcp4/addresses/routes/nameservers</code>.</p>
<p><strong>Permissions:</strong> <code>chmod 600 "$netplan_file"</code> restricts the file to root read/write only. Netplan refuses to apply configurations with world-readable permissions as a security measure.</p>
<p><strong>Apply:</strong> <code>netplan apply</code> reads the new YAML and applies it to the live network configuration. If it returns a non-zero exit code, the function reports an error.</p>
<p><strong>resolv.conf:</strong> After netplan, <code>/etc/resolv.conf</code> is also written directly with the DNS servers and search domain. This ensures DNS resolution works even if systemd-resolved doesn't pick up the netplan config immediately.</p>
<p><strong>cloud-init:</strong> If <code>/etc/cloud/cloud.cfg</code> exists (present on cloud images), the line <code>preserve_hostname: false</code> is changed to <code>true</code>. Without this, cloud-init resets the hostname back to the cloud-assigned one on every reboot.</p>
<hr>
<h3>Network Configuration — Rocky/CentOS — <code>configure_network_rocky</code></h3>
<pre><code class="language-bash">function configure_network_rocky() {
    nmcli con mod "$INTERFACE" ipv4.method manual \
        ipv4.addresses "$IP_ADDRESS/$NETMASK_CIDR" \
        ipv4.gateway "$GATEWAY" \
        ipv4.dns "$DNS_SERVERS" \
        ipv4.dns-search "$DOMAIN"
    
    nmcli con down "$INTERFACE" &amp;&amp; nmcli con up "$INTERFACE"
}
</code></pre>
<p>Rocky Linux uses NetworkManager, configured via <code>nmcli</code>. Rather than writing config files directly, <code>nmcli con mod</code> modifies the connection profile for the named interface. Setting <code>ipv4.method manual</code> switches it from DHCP to static. The connection is then brought down and back up (<code>con down</code> / <code>con up</code>) to apply the changes immediately.</p>
<hr>
<h3>Hostname Configuration — <code>configure_hostname</code></h3>
<pre><code class="language-bash">function configure_hostname() {
    hostnamectl set-hostname "$HOSTNAME"
    
    cat &gt; /etc/hosts &lt;&lt; EOF
127.0.0.1 localhost
127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME
$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME
...
EOF
}
</code></pre>
<p><code>hostnamectl set-hostname</code> is the systemd-compatible way to set the hostname. It updates three hostname types simultaneously: static (persists across reboots), transient (current session), and pretty (human-readable).</p>
<p><code>/etc/hosts</code> is then rewritten completely. This file maps hostnames to IP addresses locally, before DNS is consulted. The entries added are:</p>
<ul>
<li><code>127.0.0.1 localhost</code> — standard loopback</li>
<li><code>127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME</code> — maps both the short name and FQDN to the secondary loopback address (important for applications that do reverse lookups on the hostname)</li>
<li><code>$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME</code> — maps the machine's actual IP to both its short name and FQDN</li>
</ul>
<hr>
<h3>User Creation — <code>create_user</code></h3>
<pre><code class="language-bash">function create_user() {
    local username=$1
    local password=$2
    local add_sudo=$3
    
    if id "$username" &amp;&gt;/dev/null; then
        echo "$username:$password" | chpasswd
    else
        useradd -m -s /bin/bash "$username"
        echo "$username:$password" | chpasswd
    fi
    ...
}
</code></pre>
<p><code>id "$username"</code> checks if a user with that name already exists. <code>&amp;&gt;/dev/null</code> redirects both stdout and stderr to <code>/dev/null</code> so no output appears — we only care about the exit code. If the user exists, only their password is updated with <code>chpasswd</code>. If not, <code>useradd -m -s /bin/bash</code> creates the user with a home directory (<code>-m</code>) and Bash as their shell (<code>-s /bin/bash</code>). <code>echo "username:password" | chpasswd</code> pipes the username:password pair to <code>chpasswd</code>, which handles the hashing and applies it.</p>
<p><strong>Sudo group:</strong>
<code>if [ "$add_sudo" = "true" ]</code> checks whether admin access was requested. On Debian-based systems, <code>usermod -aG sudo "$username"</code> adds them to the <code>sudo</code> group. On RHEL-based systems it's <code>usermod -aG wheel "$username"</code> — the <code>wheel</code> group serves the same purpose there. The <code>-aG</code> flags mean append to the group list without removing from existing groups.</p>
<p>On Debian systems, users are also added to <code>adm</code> and <code>systemd-journal</code> groups, which give read access to system logs — useful for admin-level users who aren't root.</p>
<hr>
<h3>Passwordless Sudo — <code>configure_passwordless_sudo</code></h3>
<pre><code class="language-bash">function configure_passwordless_sudo() {
    cat &gt; /etc/sudoers.d/sys265 &lt;&lt; EOF
deployer ALL=(ALL) NOPASSWD: ALL
EOF
    chmod 440 /etc/sudoers.d/sys265
}
</code></pre>
<p>Creates a dedicated sudoers drop-in file at <code>/etc/sudoers.d/sys265</code>. Drop-in files in <code>/etc/sudoers.d/</code> are automatically read by sudo alongside the main <code>/etc/sudoers</code> file. This is the preferred approach over editing <code>/etc/sudoers</code> directly because it's safer — a broken drop-in file doesn't lock you out of sudo the way a broken main sudoers file can.</p>
<p>The rule <code>deployer ALL=(ALL) NOPASSWD: ALL</code> means the <code>deployer</code> user can run any command as any user without being prompted for a password. <code>chmod 440</code> sets permissions to owner/group read-only with no execute or write — sudo requires sudoers files to not be world-writable.</p>
<hr>
<h3>SSH Configuration — <code>configure_ssh</code></h3>
<pre><code class="language-bash">function configure_ssh() {
    systemctl enable sshd
    systemctl start sshd
    
    if [ "$DISABLE_ROOT_SSH" = "true" ]; then
        sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
    fi
    
    systemctl restart sshd
}
</code></pre>
<p>First installs <code>openssh-server</code> if it isn't already present (using <code>apt</code> or <code>dnf</code> depending on OS family). <code>systemctl enable sshd</code> creates the symlink so SSH starts on boot. <code>systemctl start sshd</code> starts it immediately in the current session.</p>
<p><strong>Root SSH hardening:</strong> If <code>$DISABLE_ROOT_SSH</code> is <code>"true"</code>, a <code>sed -i</code> command modifies <code>/etc/ssh/sshd_config</code> in-place. The regex <code>^#*PermitRootLogin.*</code> matches the line whether it's commented out (starting with <code>#</code>) or not, and replaces the whole line with <code>PermitRootLogin no</code>. This prevents anyone from SSH-ing in directly as root — they must log in as a regular user and <code>sudo</code> from there. <code>systemctl restart sshd</code> applies the config change.</p>
<hr>
<h3>Firewall Configuration — <code>configure_firewall</code></h3>
<pre><code class="language-bash">function configure_firewall() {
    if [ "$OS_FAMILY" = "debian" ]; then
        ufw allow 22/tcp comment 'SSH'
        ufw --force enable
    else
        firewall-cmd --permanent --add-service=ssh
        firewall-cmd --reload
    fi
}
</code></pre>
<p><strong>Ubuntu — UFW:</strong>
<code>ufw allow 22/tcp</code> creates a rule allowing SSH before enabling the firewall — critical ordering, because enabling UFW first without an SSH rule would lock you out of the machine. <code>ufw --force enable</code> enables the firewall without an interactive confirmation prompt (normally UFW warns that enabling it could disrupt SSH).</p>
<p><strong>Rocky — firewalld:</strong>
<code>firewall-cmd --permanent --add-service=ssh</code> adds the SSH service to the default zone permanently. The <code>--permanent</code> flag means it survives a reload or reboot — without it the rule only exists in the running config. <code>firewall-cmd --reload</code> applies the permanent config to the running config.</p>
<hr>
<h3>System Update — <code>update_system</code></h3>
<pre><code class="language-bash">function update_system() {
    if [ "$OS_FAMILY" = "debian" ]; then
        apt update
        apt upgrade -y
    else
        dnf update -y
    fi
}
</code></pre>
<p><code>apt update</code> refreshes the package index from the configured repositories — it doesn't install anything, just updates the list of available packages and versions. <code>apt upgrade -y</code> then upgrades all installed packages to their latest versions, with <code>-y</code> auto-confirming. On Rocky, <code>dnf update -y</code> does both steps in one command. This step is optional (prompted) because it can take several minutes on a fresh install.</p>
<hr>
<h3>Connectivity Test — <code>test_connectivity</code></h3>
<pre><code class="language-bash">function test_connectivity() {
    ping -c 2 "$GATEWAY"
    ping -c 2 "$DNS_PRIMARY"
    ping -c 2 8.8.8.8
    nslookup google.com
}
</code></pre>
<p>Runs four checks after configuration:</p>
<ol>
<li><strong>Gateway ping</strong> — <code>ping -c 2</code> sends 2 ICMP packets to the gateway. The <code>-c</code> flag limits the count so it doesn't run forever. Confirms the interface and local routing are working.</li>
<li><strong>Primary DNS ping</strong> — Same as above but to the DNS server IP. Confirms DNS is reachable at the network level.</li>
<li><strong>External ping</strong> — Pings <code>8.8.8.8</code>. Confirms routing outside the local subnet is working.</li>
<li><strong>DNS resolution</strong> — <code>nslookup google.com</code> asks the configured DNS server to resolve a public hostname. Confirms DNS is functional end-to-end. <code>&amp;&gt; /dev/null</code> suppresses output — only the exit code matters here for the success/warning message.</li>
</ol>
<p>All four print a result but none stop the script.</p>
<hr>
<h3>Summary Display — <code>display_summary</code></h3>
<pre><code class="language-bash">function display_summary() {
    echo "======================================"
    echo "  Configuration Summary"
    ...
}
</code></pre>
<p>Prints a formatted summary table of everything that was configured or will be configured. Called twice — once before confirmation to show what's about to happen, and once at the very end to confirm what was done. In the DHCP case it shows <code>DHCP (automatic)</code> for IP and gateway instead of actual values.</p>
<hr>
<h3>Main Function — <code>main</code></h3>
<p>The entry point. Execution flow:</p>
<ol>
<li><strong>Print header</strong></li>
<li><strong><code>check_root</code></strong> — exit immediately if not root</li>
<li><strong><code>detect_os</code></strong> — identify distribution family</li>
<li><strong>Detect network interface</strong> — <code>detect_interface</code> with confirmation prompt</li>
<li><strong>DHCP or static</strong> — branches into two input flows
<ul>
<li><strong>DHCP:</strong> collects DNS servers and domain only</li>
<li><strong>Static:</strong> releases any current DHCP lease, collects IP, mask, gateway, DNS, domain</li>
</ul>
</li>
<li><strong>Hostname</strong> — prompted and validated with <code>validate_hostname</code></li>
<li><strong>User creation</strong> — first user collected with username, password, and sudo choice; loop for additional users</li>
<li><strong><code>deployer</code> check</strong> — if a user named <code>deployer</code> was created, offer passwordless sudo</li>
<li><strong>SSH</strong> — yes/no prompt; if yes, prompt for root SSH disable</li>
<li><strong>Firewall</strong> — yes/no prompt</li>
<li><strong>System update</strong> — yes/no prompt</li>
<li><strong><code>display_summary</code></strong> — show everything, prompt to confirm</li>
<li><strong>Apply network</strong> — <code>configure_network_ubuntu</code> or <code>configure_network_rocky</code> depending on OS family</li>
<li><strong>Apply hostname</strong> — <code>configure_hostname</code></li>
<li><strong>Create first user</strong> — <code>create_user</code> with the first user's details</li>
<li><strong>Create additional users</strong> — loop through stored additional users and call <code>create_user</code> for each</li>
<li><strong>Passwordless sudo</strong> — <code>configure_passwordless_sudo</code> if selected</li>
<li><strong>SSH config</strong> — <code>configure_ssh</code> if selected</li>
<li><strong>Firewall</strong> — <code>configure_firewall</code> if selected</li>
<li><strong>System update</strong> — <code>update_system</code> if selected</li>
<li><strong><code>test_connectivity</code></strong></li>
<li><strong>Final <code>display_summary</code></strong> and log path</li>
<li>Print recommendation to reboot</li>
</ol>
<p>The last line of the file — <code>main "$@"</code> — calls the <code>main</code> function and passes through any command-line arguments (though none are used currently). The <code>"$@"</code> is a best practice that makes the script work correctly if arguments are ever added later.</p>
<hr>
<h2>Log File Example</h2>
<pre><code>[2026-04-01 11:05:01] INFO: Detected OS: Ubuntu 22.04.3 LTS
[2026-04-01 11:05:04] SUCCESS: Network configured successfully
[2026-04-01 11:05:05] SUCCESS: Hostname configured: web01
[2026-04-01 11:05:08] SUCCESS: User ben created
[2026-04-01 11:05:08] SUCCESS: Added ben to sudo group
[2026-04-01 11:05:12] SUCCESS: SSH configured and running
[2026-04-01 11:05:12] SUCCESS: Root SSH login disabled
[2026-04-01 11:05:13] SUCCESS: UFW configured and enabled
[2026-04-01 11:05:45] SUCCESS: System updated
[2026-04-01 11:05:46] SUCCESS: Gateway reachable: 192.168.4.1
[2026-04-01 11:05:47] SUCCESS: External connectivity working
[2026-04-01 11:05:47] SUCCESS: DNS resolution working
</code></pre>
<hr>
<h2>Related Scripts</h2>

Script | When to use it
-- | --
windows-onboard.ps1 | Equivalent onboarding for Windows machines
ad-setup.ps1 | Set up Active Directory after onboarding Windows DCs

</body></html><!--EndFragment-->
</body>
</html># 🐧 Linux Onboard — `linux-onboard.sh`

**Language:** Bash  
**Requires:** Root / sudo  
**Supported OS:** Ubuntu 20.04+, Rocky Linux 8+, CentOS, RHEL  
**Log Output:** `/var/log/linux-onboard.log`

---

## Overview

`linux-onboard.sh` is an interactive script that fully configures a fresh Linux machine. It auto-detects the distribution family (Debian-based or RHEL-based) and uses the correct tools for each — `netplan` vs `nmcli` for networking, `apt` vs `dnf` for packages, `ufw` vs `firewalld` for the firewall. It handles everything from network setup through user creation and SSH hardening.

---

## How to Run

```bash
sudo bash linux-onboard.sh
```

Or fetch from GitHub and run:

```bash
curl -O https://raw.githubusercontent.com/Benjamin20771/Scripts/main/Scripts/linux-onboard.sh
chmod +x linux-onboard.sh
sudo ./linux-onboard.sh
```

---

## Section Breakdown

### Color Variables and Log Setup

```bash
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

LOGFILE="/var/log/linux-onboard.log"
```

ANSI escape codes stored as variables for color output. `\033[` is the escape sequence that tells the terminal to change color. The numbers map to specific colors: `0;31` = red, `0;32` = green, `1;33` = bold yellow, `0;34` = blue. `NC` (No Color) is `\033[0m` — the reset code that turns coloring back off after each message so subsequent output isn't also colored.

`LOGFILE` sets the log path to `/var/log/linux-onboard.log` — the standard Linux location for system logs, which requires root to write to (another reason the script requires root).

---

### Color Output Functions

```bash
print_info()    { echo -e "${BLUE}[INFO]${NC} $1";    log "INFO: $1";    }
print_success() { echo -e "${GREEN}[SUCCESS]${NC} $1"; log "SUCCESS: $1"; }
print_error()   { echo -e "${RED}[ERROR]${NC} $1";    log "ERROR: $1";   }
print_warning() { echo -e "${YELLOW}[WARNING]${NC} $1"; log "WARNING: $1"; }
```

Four output functions that wrap `echo -e` (which processes escape sequences) with colored prefix labels. The `-e` flag is what makes the `\033[` codes actually render as colors rather than printing literally. Each function also calls `log` so output is captured to the log file. `$1` is the first argument passed to the function — in Bash, function arguments come in as `$1`, `$2`, etc.

---

### Logging — `log`

```bash
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOGFILE"
}
```

Formats a log entry with a timestamp and writes it to the log file. `date '+%Y-%m-%d %H:%M:%S'` generates the current timestamp in a consistent format. `tee -a` both appends to the file (`-a` flag) and writes to stdout — meaning log entries are written to the file and visible on screen simultaneously.

---

### Root Check — `check_root`

```bash
function check_root() {
    if [ "$EUID" -ne 0 ]; then
        print_error "This script must be run as root or with sudo"
        exit 1
    fi
}
```

`$EUID` is the Effective User ID — a special Bash variable that holds the numeric ID of the current user. Root always has UID `0`. If `$EUID` is anything other than `0`, the script isn't running with root privileges, so it prints an error and exits with code `1` (which by convention means failure). This runs as the very first thing in `main()` before any configuration is attempted.

---

### OS Detection — `detect_os`

```bash
function detect_os() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        OS=$ID
        VERSION=$VERSION_ID
        ...
    fi
}
```

`/etc/os-release` is a standard file present on virtually all modern Linux distributions that contains key-value pairs describing the OS. The `. /etc/os-release` line (dot-sourcing) loads those variables into the current shell environment, making `$ID`, `$VERSION_ID`, `$NAME`, etc. available directly.

`OS=$ID` captures the distribution identifier (e.g. `ubuntu`, `rocky`, `centos`). A `case` statement then maps this to one of two family values:

- **`debian`** — Ubuntu, Debian, and similar. Uses `apt`, `netplan`, `ufw`.
- **`rhel`** — Rocky, CentOS, RHEL, Fedora, and similar. Uses `dnf`, `nmcli`, `firewalld`.

If the OS isn't recognized, it defaults to `debian` and prints a warning. This means the script degrades gracefully on unknown distributions rather than failing outright.

---

### Input Validation Functions

#### `validate_ip`
```bash
function validate_ip() {
    local ip=$1
    if [[ $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
        IFS='.' read -ra ADDR <<< "$ip"
        for i in "${ADDR[@]}"; do
            if [ "$i" -gt 255 ]; then return 1; fi
        done
        return 0
    else
        return 1
    fi
}
```
Two-stage IPv4 validation. The `=~` operator tests the string against a regex — `^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$` matches exactly four dot-separated groups of 1–3 digits. If that passes, `IFS='.'` sets the Internal Field Separator to `.` so that `read -ra ADDR` splits the IP into an array of octets. Each octet is then checked to be `<= 255`. Returns `0` (success in Bash) if valid, `1` (failure) if not.

#### `validate_hostname`
```bash
function validate_hostname() {
    local hostname=$1
    if [[ $hostname =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?$ ]]; then
        return 0
    else
        return 1
    fi
}
```
Validates the hostname using a regex that enforces DNS naming rules: must start and end with a letter or number, can contain hyphens in the middle, maximum 63 characters. Rejects hostnames with spaces, underscores, or special characters.

---

### Input Helper Functions

#### `get_input`
```bash
function get_input() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -p "$prompt: " input
        if [ -n "$input" ]; then
            eval $var_name="'$input'"
            break
        else
            print_error "Input cannot be empty."
        fi
    done
}
```
Loops until non-empty input is provided. `read -p` shows the prompt and reads the user's input into `$input`. `[ -n "$input" ]` checks that the string is non-empty. `eval $var_name="'$input'"` dynamically sets the variable named by `$var_name` to the input value — this is how the function can set different variables depending on what name is passed in (e.g. `get_input "Enter hostname" HOSTNAME` sets the `$HOSTNAME` variable).

#### `get_input_optional`
```bash
function get_input_optional() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
}
```
Similar to `get_input` but accepts empty input. If the user just presses Enter and a default was provided, the default is used. Used for optional fields like secondary DNS where skipping is valid.

#### `get_password`
```bash
function get_password() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -s -p "$prompt: " password; echo
        read -s -p "Confirm password: " password_confirm; echo
        if [ "$password" = "$password_confirm" ] && [ -n "$password" ]; then
            eval $var_name="'$password'"
            break
        else
            print_error "Passwords do not match or are empty."
        fi
    done
}
```
`read -s` suppresses character echo so the password isn't visible while typing. The `echo` after each `read -s` manually advances to a new line since the newline from pressing Enter is suppressed along with the characters. Both entries are compared — if they match and are non-empty, the password is stored in the named variable. Otherwise it loops. Passwords are stored in plain Bash variables here (unlike PowerShell's SecureString), which is a Bash limitation — they exist in memory for the session.

#### `get_yes_no`
```bash
function get_yes_no() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
    if [[ "$response" =~ ^[Yy]$ ]]; then
        eval $var_name="true"
    else
        eval $var_name="false"
    fi
}
```
Prompts for yes/no, uses a default if the user presses Enter, and stores the string `"true"` or `"false"` in the named variable. The `=~` regex `^[Yy]$` matches a single `y` or `Y`. Storing as string `"true"`/`"false"` means callers can check with `if [ "$VAR" = "true" ]`.

---

### Network Interface Detection — `detect_interface`

```bash
function detect_interface() {
    local interface=$(ip route | grep default | awk '{print $5}' | head -n1)
    if [ -z "$interface" ]; then
        interface=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n1)
    fi
    echo "$interface"
}
```

First approach: `ip route` shows the routing table. The `default` route entry contains the interface name in column 5 — `awk '{print $5}'` extracts it. `head -n1` takes only the first result in case there are multiple default routes.

Fallback: If no default route exists (e.g. network isn't configured yet), `ip -o link show` lists all interfaces in single-line format. `awk -F': ' '{print $2}'` extracts just the interface name. `grep -v lo` filters out `lo` (the loopback interface) since that's never what we want. `head -n1` takes the first real interface.

---

### Network Configuration — Ubuntu/Netplan — `configure_network_ubuntu`

```bash
function configure_network_ubuntu() {
    local netplan_file="/etc/netplan/00-installer-config.yaml"
    
    if [ -f "$netplan_file" ]; then
        cp "$netplan_file" "${netplan_file}.backup.$(date +%Y%m%d-%H%M%S)"
    fi
    ...
    netplan apply
}
```

Ubuntu 20.04+ uses Netplan for network configuration. Netplan reads YAML files from `/etc/netplan/` and generates the underlying `systemd-networkd` or `NetworkManager` configuration.

**Backup:** Before writing anything, the existing config is copied to a timestamped backup file so you can restore it if something goes wrong.

**YAML generation:** A heredoc (`cat > "$netplan_file" << EOF`) writes the YAML configuration file. The content varies depending on DHCP vs. static and whether a secondary DNS was provided — four different heredocs handle the four combinations. The YAML structure follows Netplan's format: `network > version > ethernets > [interface name] > dhcp4/addresses/routes/nameservers`.

**Permissions:** `chmod 600 "$netplan_file"` restricts the file to root read/write only. Netplan refuses to apply configurations with world-readable permissions as a security measure.

**Apply:** `netplan apply` reads the new YAML and applies it to the live network configuration. If it returns a non-zero exit code, the function reports an error.

**resolv.conf:** After netplan, `/etc/resolv.conf` is also written directly with the DNS servers and search domain. This ensures DNS resolution works even if systemd-resolved doesn't pick up the netplan config immediately.

**cloud-init:** If `/etc/cloud/cloud.cfg` exists (present on cloud images), the line `preserve_hostname: false` is changed to `true`. Without this, cloud-init resets the hostname back to the cloud-assigned one on every reboot.

---

### Network Configuration — Rocky/CentOS — `configure_network_rocky`

```bash
function configure_network_rocky() {
    nmcli con mod "$INTERFACE" ipv4.method manual \
        ipv4.addresses "$IP_ADDRESS/$NETMASK_CIDR" \
        ipv4.gateway "$GATEWAY" \
        ipv4.dns "$DNS_SERVERS" \
        ipv4.dns-search "$DOMAIN"
    
    nmcli con down "$INTERFACE" && nmcli con up "$INTERFACE"
}
```

Rocky Linux uses NetworkManager, configured via `nmcli`. Rather than writing config files directly, `nmcli con mod` modifies the connection profile for the named interface. Setting `ipv4.method manual` switches it from DHCP to static. The connection is then brought down and back up (`con down` / `con up`) to apply the changes immediately.

---

### Hostname Configuration — `configure_hostname`

```bash
function configure_hostname() {
    hostnamectl set-hostname "$HOSTNAME"
    
    cat > /etc/hosts << EOF
127.0.0.1 localhost
127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME
$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME
...
EOF
}
```

`hostnamectl set-hostname` is the systemd-compatible way to set the hostname. It updates three hostname types simultaneously: static (persists across reboots), transient (current session), and pretty (human-readable).

`/etc/hosts` is then rewritten completely. This file maps hostnames to IP addresses locally, before DNS is consulted. The entries added are:
- `127.0.0.1 localhost` — standard loopback
- `127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME` — maps both the short name and FQDN to the secondary loopback address (important for applications that do reverse lookups on the hostname)
- `$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME` — maps the machine's actual IP to both its short name and FQDN

---

### User Creation — `create_user`

```bash
function create_user() {
    local username=$1
    local password=$2
    local add_sudo=$3
    
    if id "$username" &>/dev/null; then
        echo "$username:$password" | chpasswd
    else
        useradd -m -s /bin/bash "$username"
        echo "$username:$password" | chpasswd
    fi
    ...
}
```

`id "$username"` checks if a user with that name already exists. `&>/dev/null` redirects both stdout and stderr to `/dev/null` so no output appears — we only care about the exit code. If the user exists, only their password is updated with `chpasswd`. If not, `useradd -m -s /bin/bash` creates the user with a home directory (`-m`) and Bash as their shell (`-s /bin/bash`). `echo "username:password" | chpasswd` pipes the username:password pair to `chpasswd`, which handles the hashing and applies it.

**Sudo group:**
`if [ "$add_sudo" = "true" ]` checks whether admin access was requested. On Debian-based systems, `usermod -aG sudo "$username"` adds them to the `sudo` group. On RHEL-based systems it's `usermod -aG wheel "$username"` — the `wheel` group serves the same purpose there. The `-aG` flags mean append to the group list without removing from existing groups.

On Debian systems, users are also added to `adm` and `systemd-journal` groups, which give read access to system logs — useful for admin-level users who aren't root.

---

### Passwordless Sudo — `configure_passwordless_sudo`

```bash
function configure_passwordless_sudo() {
    cat > /etc/sudoers.d/sys265 << EOF
deployer ALL=(ALL) NOPASSWD: ALL
EOF
    chmod 440 /etc/sudoers.d/sys265
}
```

Creates a dedicated sudoers drop-in file at `/etc/sudoers.d/sys265`. Drop-in files in `/etc/sudoers.d/` are automatically read by sudo alongside the main `/etc/sudoers` file. This is the preferred approach over editing `/etc/sudoers` directly because it's safer — a broken drop-in file doesn't lock you out of sudo the way a broken main sudoers file can.

The rule `deployer ALL=(ALL) NOPASSWD: ALL` means the `deployer` user can run any command as any user without being prompted for a password. `chmod 440` sets permissions to owner/group read-only with no execute or write — sudo requires sudoers files to not be world-writable.

---

### SSH Configuration — `configure_ssh`

```bash
function configure_ssh() {
    systemctl enable sshd
    systemctl start sshd
    
    if [ "$DISABLE_ROOT_SSH" = "true" ]; then
        sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
    fi
    
    systemctl restart sshd
}
```

First installs `openssh-server` if it isn't already present (using `apt` or `dnf` depending on OS family). `systemctl enable sshd` creates the symlink so SSH starts on boot. `systemctl start sshd` starts it immediately in the current session.

**Root SSH hardening:** If `$DISABLE_ROOT_SSH` is `"true"`, a `sed -i` command modifies `/etc/ssh/sshd_config` in-place. The regex `^#*PermitRootLogin.*` matches the line whether it's commented out (starting with `#`) or not, and replaces the whole line with `PermitRootLogin no`. This prevents anyone from SSH-ing in directly as root — they must log in as a regular user and `sudo` from there. `systemctl restart sshd` applies the config change.

---

### Firewall Configuration — `configure_firewall`

```bash
function configure_firewall() {
    if [ "$OS_FAMILY" = "debian" ]; then
        ufw allow 22/tcp comment 'SSH'
        ufw --force enable
    else
        firewall-cmd --permanent --add-service=ssh
        firewall-cmd --reload
    fi
}
```

**Ubuntu — UFW:**
`ufw allow 22/tcp` creates a rule allowing SSH before enabling the firewall — critical ordering, because enabling UFW first without an SSH rule would lock you out of the machine. `ufw --force enable` enables the firewall without an interactive confirmation prompt (normally UFW warns that enabling it could disrupt SSH).

**Rocky — firewalld:**
`firewall-cmd --permanent --add-service=ssh` adds the SSH service to the default zone permanently. The `--permanent` flag means it survives a reload or reboot — without it the rule only exists in the running config. `firewall-cmd --reload` applies the permanent config to the running config.

---

### System Update — `update_system`

```bash
function update_system() {
    if [ "$OS_FAMILY" = "debian" ]; then
        apt update
        apt upgrade -y
    else
        dnf update -y
    fi
}
```

`apt update` refreshes the package index from the configured repositories — it doesn't install anything, just updates the list of available packages and versions. `apt upgrade -y` then upgrades all installed packages to their latest versions, with `-y` auto-confirming. On Rocky, `dnf update -y` does both steps in one command. This step is optional (prompted) because it can take several minutes on a fresh install.

---

### Connectivity Test — `test_connectivity`

```bash
function test_connectivity() {
    ping -c 2 "$GATEWAY"
    ping -c 2 "$DNS_PRIMARY"
    ping -c 2 8.8.8.8
    nslookup google.com
}
```

Runs four checks after configuration:

1. **Gateway ping** — `ping -c 2` sends 2 ICMP packets to the gateway. The `-c` flag limits the count so it doesn't run forever. Confirms the interface and local routing are working.
2. **Primary DNS ping** — Same as above but to the DNS server IP. Confirms DNS is reachable at the network level.
3. **External ping** — Pings `8.8.8.8`. Confirms routing outside the local subnet is working.
4. **DNS resolution** — `nslookup google.com` asks the configured DNS server to resolve a public hostname. Confirms DNS is functional end-to-end. `&> /dev/null` suppresses output — only the exit code matters here for the success/warning message.

All four print a result but none stop the script.

---

### Summary Display — `display_summary`

```bash
function display_summary() {
    echo "======================================"
    echo "  Configuration Summary"
    ...
}
```

Prints a formatted summary table of everything that was configured or will be configured. Called twice — once before confirmation to show what's about to happen, and once at the very end to confirm what was done. In the DHCP case it shows `DHCP (automatic)` for IP and gateway instead of actual values.

---

### Main Function — `main`

The entry point. Execution flow:

1. **Print header**
2. **`check_root`** — exit immediately if not root
3. **`detect_os`** — identify distribution family
4. **Detect network interface** — `detect_interface` with confirmation prompt
5. **DHCP or static** — branches into two input flows
   - **DHCP:** collects DNS servers and domain only
   - **Static:** releases any current DHCP lease, collects IP, mask, gateway, DNS, domain
6. **Hostname** — prompted and validated with `validate_hostname`
7. **User creation** — first user collected with username, password, and sudo choice; loop for additional users
8. **`deployer` check** — if a user named `deployer` was created, offer passwordless sudo
9. **SSH** — yes/no prompt; if yes, prompt for root SSH disable
10. **Firewall** — yes/no prompt
11. **System update** — yes/no prompt
12. **`display_summary`** — show everything, prompt to confirm
13. **Apply network** — `configure_network_ubuntu` or `configure_network_rocky` depending on OS family
14. **Apply hostname** — `configure_hostname`
15. **Create first user** — `create_user` with the first user's details
16. **Create additional users** — loop through stored additional users and call `create_user` for each
17. **Passwordless sudo** — `configure_passwordless_sudo` if selected
18. **SSH config** — `configure_ssh` if selected
19. **Firewall** — `configure_firewall` if selected
20. **System update** — `update_system` if selected
21. **`test_connectivity`**
22. **Final `display_summary`** and log path
23. Print recommendation to reboot

The last line of the file — `main "$@"` — calls the `main` function and passes through any command-line arguments (though none are used currently). The `"$@"` is a best practice that makes the script work correctly if arguments are ever added later.

---

## Log File Example

```
[2026-04-01 11:05:01] INFO: Detected OS: Ubuntu 22.04.3 LTS
[2026-04-01 11:05:04] SUCCESS: Network configured successfully
[2026-04-01 11:05:05] SUCCESS: Hostname configured: web01
[2026-04-01 11:05:08] SUCCESS: User ben created
[2026-04-01 11:05:08] SUCCESS: Added ben to sudo group
[2026-04-01 11:05:12] SUCCESS: SSH configured and running
[2026-04-01 11:05:12] SUCCESS: Root SSH login disabled
[2026-04-01 11:05:13] SUCCESS: UFW configured and enabled
[2026-04-01 11:05:45] SUCCESS: System updated
[2026-04-01 11:05:46] SUCCESS: Gateway reachable: 192.168.4.1
[2026-04-01 11:05:47] SUCCESS: External connectivity working
[2026-04-01 11:05:47] SUCCESS: DNS resolution working
```

---

## Related Scripts

| Script | When to use it |
|--------|---------------|
| [`[windows-onboard.ps1](https://claude.ai/chat/Windows-Onboard)`](./Windows-Onboard) | Equivalent onboarding for Windows machines |
| [`[ad-setup.ps1](https://claude.ai/chat/AD-Setup)`](./AD-Setup) | Set up Active Directory after onboarding Windows DCs |<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐧 Linux Onboard — <code>linux-onboard.sh</code></h1>
<p><strong>Language:</strong> Bash<br>
<strong>Requires:</strong> Root / sudo<br>
<strong>Supported OS:</strong> Ubuntu 20.04+, Rocky Linux 8+, CentOS, RHEL<br>
<strong>Log Output:</strong> <code>/var/log/linux-onboard.log</code></p>
<hr>
<h2>Overview</h2>
<p><code>linux-onboard.sh</code> is an interactive script that fully configures a fresh Linux machine. It auto-detects the distribution family (Debian-based or RHEL-based) and uses the correct tools for each — <code>netplan</code> vs <code>nmcli</code> for networking, <code>apt</code> vs <code>dnf</code> for packages, <code>ufw</code> vs <code>firewalld</code> for the firewall. It handles everything from network setup through user creation and SSH hardening.</p>
<hr>
<h2>How to Run</h2>
<pre><code class="language-bash">sudo bash linux-onboard.sh
</code></pre>
<p>Or fetch from GitHub and run:</p>
<pre><code class="language-bash">curl -O https://raw.githubusercontent.com/Benjamin20771/Scripts/main/Scripts/linux-onboard.sh
chmod +x linux-onboard.sh
sudo ./linux-onboard.sh
</code></pre>
<hr>
<h2>Section Breakdown</h2>
<h3>Color Variables and Log Setup</h3>
<pre><code class="language-bash">RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

LOGFILE="/var/log/linux-onboard.log"
</code></pre>
<p>ANSI escape codes stored as variables for color output. <code>\033[</code> is the escape sequence that tells the terminal to change color. The numbers map to specific colors: <code>0;31</code> = red, <code>0;32</code> = green, <code>1;33</code> = bold yellow, <code>0;34</code> = blue. <code>NC</code> (No Color) is <code>\033[0m</code> — the reset code that turns coloring back off after each message so subsequent output isn't also colored.</p>
<p><code>LOGFILE</code> sets the log path to <code>/var/log/linux-onboard.log</code> — the standard Linux location for system logs, which requires root to write to (another reason the script requires root).</p>
<hr>
<h3>Color Output Functions</h3>
<pre><code class="language-bash">print_info()    { echo -e "${BLUE}[INFO]${NC} $1";    log "INFO: $1";    }
print_success() { echo -e "${GREEN}[SUCCESS]${NC} $1"; log "SUCCESS: $1"; }
print_error()   { echo -e "${RED}[ERROR]${NC} $1";    log "ERROR: $1";   }
print_warning() { echo -e "${YELLOW}[WARNING]${NC} $1"; log "WARNING: $1"; }
</code></pre>
<p>Four output functions that wrap <code>echo -e</code> (which processes escape sequences) with colored prefix labels. The <code>-e</code> flag is what makes the <code>\033[</code> codes actually render as colors rather than printing literally. Each function also calls <code>log</code> so output is captured to the log file. <code>$1</code> is the first argument passed to the function — in Bash, function arguments come in as <code>$1</code>, <code>$2</code>, etc.</p>
<hr>
<h3>Logging — <code>log</code></h3>
<pre><code class="language-bash">log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOGFILE"
}
</code></pre>
<p>Formats a log entry with a timestamp and writes it to the log file. <code>date '+%Y-%m-%d %H:%M:%S'</code> generates the current timestamp in a consistent format. <code>tee -a</code> both appends to the file (<code>-a</code> flag) and writes to stdout — meaning log entries are written to the file and visible on screen simultaneously.</p>
<hr>
<h3>Root Check — <code>check_root</code></h3>
<pre><code class="language-bash">function check_root() {
    if [ "$EUID" -ne 0 ]; then
        print_error "This script must be run as root or with sudo"
        exit 1
    fi
}
</code></pre>
<p><code>$EUID</code> is the Effective User ID — a special Bash variable that holds the numeric ID of the current user. Root always has UID <code>0</code>. If <code>$EUID</code> is anything other than <code>0</code>, the script isn't running with root privileges, so it prints an error and exits with code <code>1</code> (which by convention means failure). This runs as the very first thing in <code>main()</code> before any configuration is attempted.</p>
<hr>
<h3>OS Detection — <code>detect_os</code></h3>
<pre><code class="language-bash">function detect_os() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        OS=$ID
        VERSION=$VERSION_ID
        ...
    fi
}
</code></pre>
<p><code>/etc/os-release</code> is a standard file present on virtually all modern Linux distributions that contains key-value pairs describing the OS. The <code>. /etc/os-release</code> line (dot-sourcing) loads those variables into the current shell environment, making <code>$ID</code>, <code>$VERSION_ID</code>, <code>$NAME</code>, etc. available directly.</p>
<p><code>OS=$ID</code> captures the distribution identifier (e.g. <code>ubuntu</code>, <code>rocky</code>, <code>centos</code>). A <code>case</code> statement then maps this to one of two family values:</p>
<ul>
<li><strong><code>debian</code></strong> — Ubuntu, Debian, and similar. Uses <code>apt</code>, <code>netplan</code>, <code>ufw</code>.</li>
<li><strong><code>rhel</code></strong> — Rocky, CentOS, RHEL, Fedora, and similar. Uses <code>dnf</code>, <code>nmcli</code>, <code>firewalld</code>.</li>
</ul>
<p>If the OS isn't recognized, it defaults to <code>debian</code> and prints a warning. This means the script degrades gracefully on unknown distributions rather than failing outright.</p>
<hr>
<h3>Input Validation Functions</h3>
<h4><code>validate_ip</code></h4>
<pre><code class="language-bash">function validate_ip() {
    local ip=$1
    if [[ $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
        IFS='.' read -ra ADDR &lt;&lt;&lt; "$ip"
        for i in "${ADDR[@]}"; do
            if [ "$i" -gt 255 ]; then return 1; fi
        done
        return 0
    else
        return 1
    fi
}
</code></pre>
<p>Two-stage IPv4 validation. The <code>=~</code> operator tests the string against a regex — <code>^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$</code> matches exactly four dot-separated groups of 1–3 digits. If that passes, <code>IFS='.'</code> sets the Internal Field Separator to <code>.</code> so that <code>read -ra ADDR</code> splits the IP into an array of octets. Each octet is then checked to be <code>&lt;= 255</code>. Returns <code>0</code> (success in Bash) if valid, <code>1</code> (failure) if not.</p>
<h4><code>validate_hostname</code></h4>
<pre><code class="language-bash">function validate_hostname() {
    local hostname=$1
    if [[ $hostname =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?$ ]]; then
        return 0
    else
        return 1
    fi
}
</code></pre>
<p>Validates the hostname using a regex that enforces DNS naming rules: must start and end with a letter or number, can contain hyphens in the middle, maximum 63 characters. Rejects hostnames with spaces, underscores, or special characters.</p>
<hr>
<h3>Input Helper Functions</h3>
<h4><code>get_input</code></h4>
<pre><code class="language-bash">function get_input() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -p "$prompt: " input
        if [ -n "$input" ]; then
            eval $var_name="'$input'"
            break
        else
            print_error "Input cannot be empty."
        fi
    done
}
</code></pre>
<p>Loops until non-empty input is provided. <code>read -p</code> shows the prompt and reads the user's input into <code>$input</code>. <code>[ -n "$input" ]</code> checks that the string is non-empty. <code>eval $var_name="'$input'"</code> dynamically sets the variable named by <code>$var_name</code> to the input value — this is how the function can set different variables depending on what name is passed in (e.g. <code>get_input "Enter hostname" HOSTNAME</code> sets the <code>$HOSTNAME</code> variable).</p>
<h4><code>get_input_optional</code></h4>
<pre><code class="language-bash">function get_input_optional() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
}
</code></pre>
<p>Similar to <code>get_input</code> but accepts empty input. If the user just presses Enter and a default was provided, the default is used. Used for optional fields like secondary DNS where skipping is valid.</p>
<h4><code>get_password</code></h4>
<pre><code class="language-bash">function get_password() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -s -p "$prompt: " password; echo
        read -s -p "Confirm password: " password_confirm; echo
        if [ "$password" = "$password_confirm" ] &amp;&amp; [ -n "$password" ]; then
            eval $var_name="'$password'"
            break
        else
            print_error "Passwords do not match or are empty."
        fi
    done
}
</code></pre>
<p><code>read -s</code> suppresses character echo so the password isn't visible while typing. The <code>echo</code> after each <code>read -s</code> manually advances to a new line since the newline from pressing Enter is suppressed along with the characters. Both entries are compared — if they match and are non-empty, the password is stored in the named variable. Otherwise it loops. Passwords are stored in plain Bash variables here (unlike PowerShell's SecureString), which is a Bash limitation — they exist in memory for the session.</p>
<h4><code>get_yes_no</code></h4>
<pre><code class="language-bash">function get_yes_no() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
    if [[ "$response" =~ ^[Yy]$ ]]; then
        eval $var_name="true"
    else
        eval $var_name="false"
    fi
}
</code></pre>
<p>Prompts for yes/no, uses a default if the user presses Enter, and stores the string <code>"true"</code> or <code>"false"</code> in the named variable. The <code>=~</code> regex <code>^[Yy]$</code> matches a single <code>y</code> or <code>Y</code>. Storing as string <code>"true"</code>/<code>"false"</code> means callers can check with <code>if [ "$VAR" = "true" ]</code>.</p>
<hr>
<h3>Network Interface Detection — <code>detect_interface</code></h3>
<pre><code class="language-bash">function detect_interface() {
    local interface=$(ip route | grep default | awk '{print $5}' | head -n1)
    if [ -z "$interface" ]; then
        interface=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n1)
    fi
    echo "$interface"
}
</code></pre>
<p>First approach: <code>ip route</code> shows the routing table. The <code>default</code> route entry contains the interface name in column 5 — <code>awk '{print $5}'</code> extracts it. <code>head -n1</code> takes only the first result in case there are multiple default routes.</p>
<p>Fallback: If no default route exists (e.g. network isn't configured yet), <code>ip -o link show</code> lists all interfaces in single-line format. <code>awk -F': ' '{print $2}'</code> extracts just the interface name. <code>grep -v lo</code> filters out <code>lo</code> (the loopback interface) since that's never what we want. <code>head -n1</code> takes the first real interface.</p>
<hr>
<h3>Network Configuration — Ubuntu/Netplan — <code>configure_network_ubuntu</code></h3>
<pre><code class="language-bash">function configure_network_ubuntu() {
    local netplan_file="/etc/netplan/00-installer-config.yaml"
    
    if [ -f "$netplan_file" ]; then
        cp "$netplan_file" "${netplan_file}.backup.$(date +%Y%m%d-%H%M%S)"
    fi
    ...
    netplan apply
}
</code></pre>
<p>Ubuntu 20.04+ uses Netplan for network configuration. Netplan reads YAML files from <code>/etc/netplan/</code> and generates the underlying <code>systemd-networkd</code> or <code>NetworkManager</code> configuration.</p>
<p><strong>Backup:</strong> Before writing anything, the existing config is copied to a timestamped backup file so you can restore it if something goes wrong.</p>
<p><strong>YAML generation:</strong> A heredoc (<code>cat &gt; "$netplan_file" &lt;&lt; EOF</code>) writes the YAML configuration file. The content varies depending on DHCP vs. static and whether a secondary DNS was provided — four different heredocs handle the four combinations. The YAML structure follows Netplan's format: <code>network &gt; version &gt; ethernets &gt; [interface name] &gt; dhcp4/addresses/routes/nameservers</code>.</p>
<p><strong>Permissions:</strong> <code>chmod 600 "$netplan_file"</code> restricts the file to root read/write only. Netplan refuses to apply configurations with world-readable permissions as a security measure.</p>
<p><strong>Apply:</strong> <code>netplan apply</code> reads the new YAML and applies it to the live network configuration. If it returns a non-zero exit code, the function reports an error.</p>
<p><strong>resolv.conf:</strong> After netplan, <code>/etc/resolv.conf</code> is also written directly with the DNS servers and search domain. This ensures DNS resolution works even if systemd-resolved doesn't pick up the netplan config immediately.</p>
<p><strong>cloud-init:</strong> If <code>/etc/cloud/cloud.cfg</code> exists (present on cloud images), the line <code>preserve_hostname: false</code> is changed to <code>true</code>. Without this, cloud-init resets the hostname back to the cloud-assigned one on every reboot.</p>
<hr>
<h3>Network Configuration — Rocky/CentOS — <code>configure_network_rocky</code></h3>
<pre><code class="language-bash">function configure_network_rocky() {
    nmcli con mod "$INTERFACE" ipv4.method manual \
        ipv4.addresses "$IP_ADDRESS/$NETMASK_CIDR" \
        ipv4.gateway "$GATEWAY" \
        ipv4.dns "$DNS_SERVERS" \
        ipv4.dns-search "$DOMAIN"
    
    nmcli con down "$INTERFACE" &amp;&amp; nmcli con up "$INTERFACE"
}
</code></pre>
<p>Rocky Linux uses NetworkManager, configured via <code>nmcli</code>. Rather than writing config files directly, <code>nmcli con mod</code> modifies the connection profile for the named interface. Setting <code>ipv4.method manual</code> switches it from DHCP to static. The connection is then brought down and back up (<code>con down</code> / <code>con up</code>) to apply the changes immediately.</p>
<hr>
<h3>Hostname Configuration — <code>configure_hostname</code></h3>
<pre><code class="language-bash">function configure_hostname() {
    hostnamectl set-hostname "$HOSTNAME"
    
    cat &gt; /etc/hosts &lt;&lt; EOF
127.0.0.1 localhost
127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME
$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME
...
EOF
}
</code></pre>
<p><code>hostnamectl set-hostname</code> is the systemd-compatible way to set the hostname. It updates three hostname types simultaneously: static (persists across reboots), transient (current session), and pretty (human-readable).</p>
<p><code>/etc/hosts</code> is then rewritten completely. This file maps hostnames to IP addresses locally, before DNS is consulted. The entries added are:</p>
<ul>
<li><code>127.0.0.1 localhost</code> — standard loopback</li>
<li><code>127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME</code> — maps both the short name and FQDN to the secondary loopback address (important for applications that do reverse lookups on the hostname)</li>
<li><code>$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME</code> — maps the machine's actual IP to both its short name and FQDN</li>
</ul>
<hr>
<h3>User Creation — <code>create_user</code></h3>
<pre><code class="language-bash">function create_user() {
    local username=$1
    local password=$2
    local add_sudo=$3
    
    if id "$username" &amp;&gt;/dev/null; then
        echo "$username:$password" | chpasswd
    else
        useradd -m -s /bin/bash "$username"
        echo "$username:$password" | chpasswd
    fi
    ...
}
</code></pre>
<p><code>id "$username"</code> checks if a user with that name already exists. <code>&amp;&gt;/dev/null</code> redirects both stdout and stderr to <code>/dev/null</code> so no output appears — we only care about the exit code. If the user exists, only their password is updated with <code>chpasswd</code>. If not, <code>useradd -m -s /bin/bash</code> creates the user with a home directory (<code>-m</code>) and Bash as their shell (<code>-s /bin/bash</code>). <code>echo "username:password" | chpasswd</code> pipes the username:password pair to <code>chpasswd</code>, which handles the hashing and applies it.</p>
<p><strong>Sudo group:</strong>
<code>if [ "$add_sudo" = "true" ]</code> checks whether admin access was requested. On Debian-based systems, <code>usermod -aG sudo "$username"</code> adds them to the <code>sudo</code> group. On RHEL-based systems it's <code>usermod -aG wheel "$username"</code> — the <code>wheel</code> group serves the same purpose there. The <code>-aG</code> flags mean append to the group list without removing from existing groups.</p>
<p>On Debian systems, users are also added to <code>adm</code> and <code>systemd-journal</code> groups, which give read access to system logs — useful for admin-level users who aren't root.</p>
<hr>
<h3>Passwordless Sudo — <code>configure_passwordless_sudo</code></h3>
<pre><code class="language-bash">function configure_passwordless_sudo() {
    cat &gt; /etc/sudoers.d/sys265 &lt;&lt; EOF
deployer ALL=(ALL) NOPASSWD: ALL
EOF
    chmod 440 /etc/sudoers.d/sys265
}
</code></pre>
<p>Creates a dedicated sudoers drop-in file at <code>/etc/sudoers.d/sys265</code>. Drop-in files in <code>/etc/sudoers.d/</code> are automatically read by sudo alongside the main <code>/etc/sudoers</code> file. This is the preferred approach over editing <code>/etc/sudoers</code> directly because it's safer — a broken drop-in file doesn't lock you out of sudo the way a broken main sudoers file can.</p>
<p>The rule <code>deployer ALL=(ALL) NOPASSWD: ALL</code> means the <code>deployer</code> user can run any command as any user without being prompted for a password. <code>chmod 440</code> sets permissions to owner/group read-only with no execute or write — sudo requires sudoers files to not be world-writable.</p>
<hr>
<h3>SSH Configuration — <code>configure_ssh</code></h3>
<pre><code class="language-bash">function configure_ssh() {
    systemctl enable sshd
    systemctl start sshd
    
    if [ "$DISABLE_ROOT_SSH" = "true" ]; then
        sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
    fi
    
    systemctl restart sshd
}
</code></pre>
<p>First installs <code>openssh-server</code> if it isn't already present (using <code>apt</code> or <code>dnf</code> depending on OS family). <code>systemctl enable sshd</code> creates the symlink so SSH starts on boot. <code>systemctl start sshd</code> starts it immediately in the current session.</p>
<p><strong>Root SSH hardening:</strong> If <code>$DISABLE_ROOT_SSH</code> is <code>"true"</code>, a <code>sed -i</code> command modifies <code>/etc/ssh/sshd_config</code> in-place. The regex <code>^#*PermitRootLogin.*</code> matches the line whether it's commented out (starting with <code>#</code>) or not, and replaces the whole line with <code>PermitRootLogin no</code>. This prevents anyone from SSH-ing in directly as root — they must log in as a regular user and <code>sudo</code> from there. <code>systemctl restart sshd</code> applies the config change.</p>
<hr>
<h3>Firewall Configuration — <code>configure_firewall</code></h3>
<pre><code class="language-bash">function configure_firewall() {
    if [ "$OS_FAMILY" = "debian" ]; then
        ufw allow 22/tcp comment 'SSH'
        ufw --force enable
    else
        firewall-cmd --permanent --add-service=ssh
        firewall-cmd --reload
    fi
}
</code></pre>
<p><strong>Ubuntu — UFW:</strong>
<code>ufw allow 22/tcp</code> creates a rule allowing SSH before enabling the firewall — critical ordering, because enabling UFW first without an SSH rule would lock you out of the machine. <code>ufw --force enable</code> enables the firewall without an interactive confirmation prompt (normally UFW warns that enabling it could disrupt SSH).</p>
<p><strong>Rocky — firewalld:</strong>
<code>firewall-cmd --permanent --add-service=ssh</code> adds the SSH service to the default zone permanently. The <code>--permanent</code> flag means it survives a reload or reboot — without it the rule only exists in the running config. <code>firewall-cmd --reload</code> applies the permanent config to the running config.</p>
<hr>
<h3>System Update — <code>update_system</code></h3>
<pre><code class="language-bash">function update_system() {
    if [ "$OS_FAMILY" = "debian" ]; then
        apt update
        apt upgrade -y
    else
        dnf update -y
    fi
}
</code></pre>
<p><code>apt update</code> refreshes the package index from the configured repositories — it doesn't install anything, just updates the list of available packages and versions. <code>apt upgrade -y</code> then upgrades all installed packages to their latest versions, with <code>-y</code> auto-confirming. On Rocky, <code>dnf update -y</code> does both steps in one command. This step is optional (prompted) because it can take several minutes on a fresh install.</p>
<hr>
<h3>Connectivity Test — <code>test_connectivity</code></h3>
<pre><code class="language-bash">function test_connectivity() {
    ping -c 2 "$GATEWAY"
    ping -c 2 "$DNS_PRIMARY"
    ping -c 2 8.8.8.8
    nslookup google.com
}
</code></pre>
<p>Runs four checks after configuration:</p>
<ol>
<li><strong>Gateway ping</strong> — <code>ping -c 2</code> sends 2 ICMP packets to the gateway. The <code>-c</code> flag limits the count so it doesn't run forever. Confirms the interface and local routing are working.</li>
<li><strong>Primary DNS ping</strong> — Same as above but to the DNS server IP. Confirms DNS is reachable at the network level.</li>
<li><strong>External ping</strong> — Pings <code>8.8.8.8</code>. Confirms routing outside the local subnet is working.</li>
<li><strong>DNS resolution</strong> — <code>nslookup google.com</code> asks the configured DNS server to resolve a public hostname. Confirms DNS is functional end-to-end. <code>&amp;&gt; /dev/null</code> suppresses output — only the exit code matters here for the success/warning message.</li>
</ol>
<p>All four print a result but none stop the script.</p>
<hr>
<h3>Summary Display — <code>display_summary</code></h3>
<pre><code class="language-bash">function display_summary() {
    echo "======================================"
    echo "  Configuration Summary"
    ...
}
</code></pre>
<p>Prints a formatted summary table of everything that was configured or will be configured. Called twice — once before confirmation to show what's about to happen, and once at the very end to confirm what was done. In the DHCP case it shows <code>DHCP (automatic)</code> for IP and gateway instead of actual values.</p>
<hr>
<h3>Main Function — <code>main</code></h3>
<p>The entry point. Execution flow:</p>
<ol>
<li><strong>Print header</strong></li>
<li><strong><code>check_root</code></strong> — exit immediately if not root</li>
<li><strong><code>detect_os</code></strong> — identify distribution family</li>
<li><strong>Detect network interface</strong> — <code>detect_interface</code> with confirmation prompt</li>
<li><strong>DHCP or static</strong> — branches into two input flows
<ul>
<li><strong>DHCP:</strong> collects DNS servers and domain only</li>
<li><strong>Static:</strong> releases any current DHCP lease, collects IP, mask, gateway, DNS, domain</li>
</ul>
</li>
<li><strong>Hostname</strong> — prompted and validated with <code>validate_hostname</code></li>
<li><strong>User creation</strong> — first user collected with username, password, and sudo choice; loop for additional users</li>
<li><strong><code>deployer</code> check</strong> — if a user named <code>deployer</code> was created, offer passwordless sudo</li>
<li><strong>SSH</strong> — yes/no prompt; if yes, prompt for root SSH disable</li>
<li><strong>Firewall</strong> — yes/no prompt</li>
<li><strong>System update</strong> — yes/no prompt</li>
<li><strong><code>display_summary</code></strong> — show everything, prompt to confirm</li>
<li><strong>Apply network</strong> — <code>configure_network_ubuntu</code> or <code>configure_network_rocky</code> depending on OS family</li>
<li><strong>Apply hostname</strong> — <code>configure_hostname</code></li>
<li><strong>Create first user</strong> — <code>create_user</code> with the first user's details</li>
<li><strong>Create additional users</strong> — loop through stored additional users and call <code>create_user</code> for each</li>
<li><strong>Passwordless sudo</strong> — <code>configure_passwordless_sudo</code> if selected</li>
<li><strong>SSH config</strong> — <code>configure_ssh</code> if selected</li>
<li><strong>Firewall</strong> — <code>configure_firewall</code> if selected</li>
<li><strong>System update</strong> — <code>update_system</code> if selected</li>
<li><strong><code>test_connectivity</code></strong></li>
<li><strong>Final <code>display_summary</code></strong> and log path</li>
<li>Print recommendation to reboot</li>
</ol>
<p>The last line of the file — <code>main "$@"</code> — calls the <code>main</code> function and passes through any command-line arguments (though none are used currently). The <code>"$@"</code> is a best practice that makes the script work correctly if arguments are ever added later.</p>
<hr>
<h2>Log File Example</h2>
<pre><code>[2026-04-01 11:05:01] INFO: Detected OS: Ubuntu 22.04.3 LTS
[2026-04-01 11:05:04] SUCCESS: Network configured successfully
[2026-04-01 11:05:05] SUCCESS: Hostname configured: web01
[2026-04-01 11:05:08] SUCCESS: User ben created
[2026-04-01 11:05:08] SUCCESS: Added ben to sudo group
[2026-04-01 11:05:12] SUCCESS: SSH configured and running
[2026-04-01 11:05:12] SUCCESS: Root SSH login disabled
[2026-04-01 11:05:13] SUCCESS: UFW configured and enabled
[2026-04-01 11:05:45] SUCCESS: System updated
[2026-04-01 11:05:46] SUCCESS: Gateway reachable: 192.168.4.1
[2026-04-01 11:05:47] SUCCESS: External connectivity working
[2026-04-01 11:05:47] SUCCESS: DNS resolution working
</code></pre>
<hr>
<h2>Related Scripts</h2>

Script | When to use it
-- | --
windows-onboard.ps1 | Equivalent onboarding for Windows machines
ad-setup.ps1 | Set up Active Directory after onboarding Windows DCs

</body></html><!--EndFragment-->
</body>
</html># 🐧 Linux Onboard — `linux-onboard.sh`

**Language:** Bash  
**Requires:** Root / sudo  
**Supported OS:** Ubuntu 20.04+, Rocky Linux 8+, CentOS, RHEL  
**Log Output:** `/var/log/linux-onboard.log`

---

## Overview

`linux-onboard.sh` is an interactive script that fully configures a fresh Linux machine. It auto-detects the distribution family (Debian-based or RHEL-based) and uses the correct tools for each — `netplan` vs `nmcli` for networking, `apt` vs `dnf` for packages, `ufw` vs `firewalld` for the firewall. It handles everything from network setup through user creation and SSH hardening.

---

## How to Run

```bash
sudo bash linux-onboard.sh
```

Or fetch from GitHub and run:

```bash
curl -O https://raw.githubusercontent.com/Benjamin20771/Scripts/main/Scripts/linux-onboard.sh
chmod +x linux-onboard.sh
sudo ./linux-onboard.sh
```

---

## Section Breakdown

### Color Variables and Log Setup

```bash
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

LOGFILE="/var/log/linux-onboard.log"
```

ANSI escape codes stored as variables for color output. `\033[` is the escape sequence that tells the terminal to change color. The numbers map to specific colors: `0;31` = red, `0;32` = green, `1;33` = bold yellow, `0;34` = blue. `NC` (No Color) is `\033[0m` — the reset code that turns coloring back off after each message so subsequent output isn't also colored.

`LOGFILE` sets the log path to `/var/log/linux-onboard.log` — the standard Linux location for system logs, which requires root to write to (another reason the script requires root).

---

### Color Output Functions

```bash
print_info()    { echo -e "${BLUE}[INFO]${NC} $1";    log "INFO: $1";    }
print_success() { echo -e "${GREEN}[SUCCESS]${NC} $1"; log "SUCCESS: $1"; }
print_error()   { echo -e "${RED}[ERROR]${NC} $1";    log "ERROR: $1";   }
print_warning() { echo -e "${YELLOW}[WARNING]${NC} $1"; log "WARNING: $1"; }
```

Four output functions that wrap `echo -e` (which processes escape sequences) with colored prefix labels. The `-e` flag is what makes the `\033[` codes actually render as colors rather than printing literally. Each function also calls `log` so output is captured to the log file. `$1` is the first argument passed to the function — in Bash, function arguments come in as `$1`, `$2`, etc.

---

### Logging — `log`

```bash
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOGFILE"
}
```

Formats a log entry with a timestamp and writes it to the log file. `date '+%Y-%m-%d %H:%M:%S'` generates the current timestamp in a consistent format. `tee -a` both appends to the file (`-a` flag) and writes to stdout — meaning log entries are written to the file and visible on screen simultaneously.

---

### Root Check — `check_root`

```bash
function check_root() {
    if [ "$EUID" -ne 0 ]; then
        print_error "This script must be run as root or with sudo"
        exit 1
    fi
}
```

`$EUID` is the Effective User ID — a special Bash variable that holds the numeric ID of the current user. Root always has UID `0`. If `$EUID` is anything other than `0`, the script isn't running with root privileges, so it prints an error and exits with code `1` (which by convention means failure). This runs as the very first thing in `main()` before any configuration is attempted.

---

### OS Detection — `detect_os`

```bash
function detect_os() {
    if [ -f /etc/os-release ]; then
        . /etc/os-release
        OS=$ID
        VERSION=$VERSION_ID
        ...
    fi
}
```

`/etc/os-release` is a standard file present on virtually all modern Linux distributions that contains key-value pairs describing the OS. The `. /etc/os-release` line (dot-sourcing) loads those variables into the current shell environment, making `$ID`, `$VERSION_ID`, `$NAME`, etc. available directly.

`OS=$ID` captures the distribution identifier (e.g. `ubuntu`, `rocky`, `centos`). A `case` statement then maps this to one of two family values:

- **`debian`** — Ubuntu, Debian, and similar. Uses `apt`, `netplan`, `ufw`.
- **`rhel`** — Rocky, CentOS, RHEL, Fedora, and similar. Uses `dnf`, `nmcli`, `firewalld`.

If the OS isn't recognized, it defaults to `debian` and prints a warning. This means the script degrades gracefully on unknown distributions rather than failing outright.

---

### Input Validation Functions

#### `validate_ip`
```bash
function validate_ip() {
    local ip=$1
    if [[ $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
        IFS='.' read -ra ADDR <<< "$ip"
        for i in "${ADDR[@]}"; do
            if [ "$i" -gt 255 ]; then return 1; fi
        done
        return 0
    else
        return 1
    fi
}
```
Two-stage IPv4 validation. The `=~` operator tests the string against a regex — `^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$` matches exactly four dot-separated groups of 1–3 digits. If that passes, `IFS='.'` sets the Internal Field Separator to `.` so that `read -ra ADDR` splits the IP into an array of octets. Each octet is then checked to be `<= 255`. Returns `0` (success in Bash) if valid, `1` (failure) if not.

#### `validate_hostname`
```bash
function validate_hostname() {
    local hostname=$1
    if [[ $hostname =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?$ ]]; then
        return 0
    else
        return 1
    fi
}
```
Validates the hostname using a regex that enforces DNS naming rules: must start and end with a letter or number, can contain hyphens in the middle, maximum 63 characters. Rejects hostnames with spaces, underscores, or special characters.

---

### Input Helper Functions

#### `get_input`
```bash
function get_input() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -p "$prompt: " input
        if [ -n "$input" ]; then
            eval $var_name="'$input'"
            break
        else
            print_error "Input cannot be empty."
        fi
    done
}
```
Loops until non-empty input is provided. `read -p` shows the prompt and reads the user's input into `$input`. `[ -n "$input" ]` checks that the string is non-empty. `eval $var_name="'$input'"` dynamically sets the variable named by `$var_name` to the input value — this is how the function can set different variables depending on what name is passed in (e.g. `get_input "Enter hostname" HOSTNAME` sets the `$HOSTNAME` variable).

#### `get_input_optional`
```bash
function get_input_optional() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
}
```
Similar to `get_input` but accepts empty input. If the user just presses Enter and a default was provided, the default is used. Used for optional fields like secondary DNS where skipping is valid.

#### `get_password`
```bash
function get_password() {
    local prompt=$1
    local var_name=$2
    while true; do
        read -s -p "$prompt: " password; echo
        read -s -p "Confirm password: " password_confirm; echo
        if [ "$password" = "$password_confirm" ] && [ -n "$password" ]; then
            eval $var_name="'$password'"
            break
        else
            print_error "Passwords do not match or are empty."
        fi
    done
}
```
`read -s` suppresses character echo so the password isn't visible while typing. The `echo` after each `read -s` manually advances to a new line since the newline from pressing Enter is suppressed along with the characters. Both entries are compared — if they match and are non-empty, the password is stored in the named variable. Otherwise it loops. Passwords are stored in plain Bash variables here (unlike PowerShell's SecureString), which is a Bash limitation — they exist in memory for the session.

#### `get_yes_no`
```bash
function get_yes_no() {
    local prompt=$1
    local default=$2
    local var_name=$3
    ...
    if [[ "$response" =~ ^[Yy]$ ]]; then
        eval $var_name="true"
    else
        eval $var_name="false"
    fi
}
```
Prompts for yes/no, uses a default if the user presses Enter, and stores the string `"true"` or `"false"` in the named variable. The `=~` regex `^[Yy]$` matches a single `y` or `Y`. Storing as string `"true"`/`"false"` means callers can check with `if [ "$VAR" = "true" ]`.

---

### Network Interface Detection — `detect_interface`

```bash
function detect_interface() {
    local interface=$(ip route | grep default | awk '{print $5}' | head -n1)
    if [ -z "$interface" ]; then
        interface=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n1)
    fi
    echo "$interface"
}
```

First approach: `ip route` shows the routing table. The `default` route entry contains the interface name in column 5 — `awk '{print $5}'` extracts it. `head -n1` takes only the first result in case there are multiple default routes.

Fallback: If no default route exists (e.g. network isn't configured yet), `ip -o link show` lists all interfaces in single-line format. `awk -F': ' '{print $2}'` extracts just the interface name. `grep -v lo` filters out `lo` (the loopback interface) since that's never what we want. `head -n1` takes the first real interface.

---

### Network Configuration — Ubuntu/Netplan — `configure_network_ubuntu`

```bash
function configure_network_ubuntu() {
    local netplan_file="/etc/netplan/00-installer-config.yaml"
    
    if [ -f "$netplan_file" ]; then
        cp "$netplan_file" "${netplan_file}.backup.$(date +%Y%m%d-%H%M%S)"
    fi
    ...
    netplan apply
}
```

Ubuntu 20.04+ uses Netplan for network configuration. Netplan reads YAML files from `/etc/netplan/` and generates the underlying `systemd-networkd` or `NetworkManager` configuration.

**Backup:** Before writing anything, the existing config is copied to a timestamped backup file so you can restore it if something goes wrong.

**YAML generation:** A heredoc (`cat > "$netplan_file" << EOF`) writes the YAML configuration file. The content varies depending on DHCP vs. static and whether a secondary DNS was provided — four different heredocs handle the four combinations. The YAML structure follows Netplan's format: `network > version > ethernets > [interface name] > dhcp4/addresses/routes/nameservers`.

**Permissions:** `chmod 600 "$netplan_file"` restricts the file to root read/write only. Netplan refuses to apply configurations with world-readable permissions as a security measure.

**Apply:** `netplan apply` reads the new YAML and applies it to the live network configuration. If it returns a non-zero exit code, the function reports an error.

**resolv.conf:** After netplan, `/etc/resolv.conf` is also written directly with the DNS servers and search domain. This ensures DNS resolution works even if systemd-resolved doesn't pick up the netplan config immediately.

**cloud-init:** If `/etc/cloud/cloud.cfg` exists (present on cloud images), the line `preserve_hostname: false` is changed to `true`. Without this, cloud-init resets the hostname back to the cloud-assigned one on every reboot.

---

### Network Configuration — Rocky/CentOS — `configure_network_rocky`

```bash
function configure_network_rocky() {
    nmcli con mod "$INTERFACE" ipv4.method manual \
        ipv4.addresses "$IP_ADDRESS/$NETMASK_CIDR" \
        ipv4.gateway "$GATEWAY" \
        ipv4.dns "$DNS_SERVERS" \
        ipv4.dns-search "$DOMAIN"
    
    nmcli con down "$INTERFACE" && nmcli con up "$INTERFACE"
}
```

Rocky Linux uses NetworkManager, configured via `nmcli`. Rather than writing config files directly, `nmcli con mod` modifies the connection profile for the named interface. Setting `ipv4.method manual` switches it from DHCP to static. The connection is then brought down and back up (`con down` / `con up`) to apply the changes immediately.

---

### Hostname Configuration — `configure_hostname`

```bash
function configure_hostname() {
    hostnamectl set-hostname "$HOSTNAME"
    
    cat > /etc/hosts << EOF
127.0.0.1 localhost
127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME
$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME
...
EOF
}
```

`hostnamectl set-hostname` is the systemd-compatible way to set the hostname. It updates three hostname types simultaneously: static (persists across reboots), transient (current session), and pretty (human-readable).

`/etc/hosts` is then rewritten completely. This file maps hostnames to IP addresses locally, before DNS is consulted. The entries added are:
- `127.0.0.1 localhost` — standard loopback
- `127.0.1.1 $HOSTNAME.$DOMAIN $HOSTNAME` — maps both the short name and FQDN to the secondary loopback address (important for applications that do reverse lookups on the hostname)
- `$IP_ADDRESS $HOSTNAME.$DOMAIN $HOSTNAME` — maps the machine's actual IP to both its short name and FQDN

---

### User Creation — `create_user`

```bash
function create_user() {
    local username=$1
    local password=$2
    local add_sudo=$3
    
    if id "$username" &>/dev/null; then
        echo "$username:$password" | chpasswd
    else
        useradd -m -s /bin/bash "$username"
        echo "$username:$password" | chpasswd
    fi
    ...
}
```

`id "$username"` checks if a user with that name already exists. `&>/dev/null` redirects both stdout and stderr to `/dev/null` so no output appears — we only care about the exit code. If the user exists, only their password is updated with `chpasswd`. If not, `useradd -m -s /bin/bash` creates the user with a home directory (`-m`) and Bash as their shell (`-s /bin/bash`). `echo "username:password" | chpasswd` pipes the username:password pair to `chpasswd`, which handles the hashing and applies it.

**Sudo group:**
`if [ "$add_sudo" = "true" ]` checks whether admin access was requested. On Debian-based systems, `usermod -aG sudo "$username"` adds them to the `sudo` group. On RHEL-based systems it's `usermod -aG wheel "$username"` — the `wheel` group serves the same purpose there. The `-aG` flags mean append to the group list without removing from existing groups.

On Debian systems, users are also added to `adm` and `systemd-journal` groups, which give read access to system logs — useful for admin-level users who aren't root.

---

### Passwordless Sudo — `configure_passwordless_sudo`

```bash
function configure_passwordless_sudo() {
    cat > /etc/sudoers.d/sys265 << EOF
deployer ALL=(ALL) NOPASSWD: ALL
EOF
    chmod 440 /etc/sudoers.d/sys265
}
```

Creates a dedicated sudoers drop-in file at `/etc/sudoers.d/sys265`. Drop-in files in `/etc/sudoers.d/` are automatically read by sudo alongside the main `/etc/sudoers` file. This is the preferred approach over editing `/etc/sudoers` directly because it's safer — a broken drop-in file doesn't lock you out of sudo the way a broken main sudoers file can.

The rule `deployer ALL=(ALL) NOPASSWD: ALL` means the `deployer` user can run any command as any user without being prompted for a password. `chmod 440` sets permissions to owner/group read-only with no execute or write — sudo requires sudoers files to not be world-writable.

---

### SSH Configuration — `configure_ssh`

```bash
function configure_ssh() {
    systemctl enable sshd
    systemctl start sshd
    
    if [ "$DISABLE_ROOT_SSH" = "true" ]; then
        sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
    fi
    
    systemctl restart sshd
}
```

First installs `openssh-server` if it isn't already present (using `apt` or `dnf` depending on OS family). `systemctl enable sshd` creates the symlink so SSH starts on boot. `systemctl start sshd` starts it immediately in the current session.

**Root SSH hardening:** If `$DISABLE_ROOT_SSH` is `"true"`, a `sed -i` command modifies `/etc/ssh/sshd_config` in-place. The regex `^#*PermitRootLogin.*` matches the line whether it's commented out (starting with `#`) or not, and replaces the whole line with `PermitRootLogin no`. This prevents anyone from SSH-ing in directly as root — they must log in as a regular user and `sudo` from there. `systemctl restart sshd` applies the config change.

---

### Firewall Configuration — `configure_firewall`

```bash
function configure_firewall() {
    if [ "$OS_FAMILY" = "debian" ]; then
        ufw allow 22/tcp comment 'SSH'
        ufw --force enable
    else
        firewall-cmd --permanent --add-service=ssh
        firewall-cmd --reload
    fi
}
```

**Ubuntu — UFW:**
`ufw allow 22/tcp` creates a rule allowing SSH before enabling the firewall — critical ordering, because enabling UFW first without an SSH rule would lock you out of the machine. `ufw --force enable` enables the firewall without an interactive confirmation prompt (normally UFW warns that enabling it could disrupt SSH).

**Rocky — firewalld:**
`firewall-cmd --permanent --add-service=ssh` adds the SSH service to the default zone permanently. The `--permanent` flag means it survives a reload or reboot — without it the rule only exists in the running config. `firewall-cmd --reload` applies the permanent config to the running config.

---

### System Update — `update_system`

```bash
function update_system() {
    if [ "$OS_FAMILY" = "debian" ]; then
        apt update
        apt upgrade -y
    else
        dnf update -y
    fi
}
```

`apt update` refreshes the package index from the configured repositories — it doesn't install anything, just updates the list of available packages and versions. `apt upgrade -y` then upgrades all installed packages to their latest versions, with `-y` auto-confirming. On Rocky, `dnf update -y` does both steps in one command. This step is optional (prompted) because it can take several minutes on a fresh install.

---

### Connectivity Test — `test_connectivity`

```bash
function test_connectivity() {
    ping -c 2 "$GATEWAY"
    ping -c 2 "$DNS_PRIMARY"
    ping -c 2 8.8.8.8
    nslookup google.com
}
```

Runs four checks after configuration:

1. **Gateway ping** — `ping -c 2` sends 2 ICMP packets to the gateway. The `-c` flag limits the count so it doesn't run forever. Confirms the interface and local routing are working.
2. **Primary DNS ping** — Same as above but to the DNS server IP. Confirms DNS is reachable at the network level.
3. **External ping** — Pings `8.8.8.8`. Confirms routing outside the local subnet is working.
4. **DNS resolution** — `nslookup google.com` asks the configured DNS server to resolve a public hostname. Confirms DNS is functional end-to-end. `&> /dev/null` suppresses output — only the exit code matters here for the success/warning message.

All four print a result but none stop the script.

---

### Summary Display — `display_summary`

```bash
function display_summary() {
    echo "======================================"
    echo "  Configuration Summary"
    ...
}
```

Prints a formatted summary table of everything that was configured or will be configured. Called twice — once before confirmation to show what's about to happen, and once at the very end to confirm what was done. In the DHCP case it shows `DHCP (automatic)` for IP and gateway instead of actual values.

---

### Main Function — `main`

The entry point. Execution flow:

1. **Print header**
2. **`check_root`** — exit immediately if not root
3. **`detect_os`** — identify distribution family
4. **Detect network interface** — `detect_interface` with confirmation prompt
5. **DHCP or static** — branches into two input flows
   - **DHCP:** collects DNS servers and domain only
   - **Static:** releases any current DHCP lease, collects IP, mask, gateway, DNS, domain
6. **Hostname** — prompted and validated with `validate_hostname`
7. **User creation** — first user collected with username, password, and sudo choice; loop for additional users
8. **`deployer` check** — if a user named `deployer` was created, offer passwordless sudo
9. **SSH** — yes/no prompt; if yes, prompt for root SSH disable
10. **Firewall** — yes/no prompt
11. **System update** — yes/no prompt
12. **`display_summary`** — show everything, prompt to confirm
13. **Apply network** — `configure_network_ubuntu` or `configure_network_rocky` depending on OS family
14. **Apply hostname** — `configure_hostname`
15. **Create first user** — `create_user` with the first user's details
16. **Create additional users** — loop through stored additional users and call `create_user` for each
17. **Passwordless sudo** — `configure_passwordless_sudo` if selected
18. **SSH config** — `configure_ssh` if selected
19. **Firewall** — `configure_firewall` if selected
20. **System update** — `update_system` if selected
21. **`test_connectivity`**
22. **Final `display_summary`** and log path
23. Print recommendation to reboot

The last line of the file — `main "$@"` — calls the `main` function and passes through any command-line arguments (though none are used currently). The `"$@"` is a best practice that makes the script work correctly if arguments are ever added later.

---

## Log File Example

```
[2026-04-01 11:05:01] INFO: Detected OS: Ubuntu 22.04.3 LTS
[2026-04-01 11:05:04] SUCCESS: Network configured successfully
[2026-04-01 11:05:05] SUCCESS: Hostname configured: web01
[2026-04-01 11:05:08] SUCCESS: User ben created
[2026-04-01 11:05:08] SUCCESS: Added ben to sudo group
[2026-04-01 11:05:12] SUCCESS: SSH configured and running
[2026-04-01 11:05:12] SUCCESS: Root SSH login disabled
[2026-04-01 11:05:13] SUCCESS: UFW configured and enabled
[2026-04-01 11:05:45] SUCCESS: System updated
[2026-04-01 11:05:46] SUCCESS: Gateway reachable: 192.168.4.1
[2026-04-01 11:05:47] SUCCESS: External connectivity working
[2026-04-01 11:05:47] SUCCESS: DNS resolution working
```

---

## Related Scripts

| Script | When to use it |
|--------|---------------|
| [`[windows-onboard.ps1](https://claude.ai/chat/Windows-Onboard)`](./Windows-Onboard) | Equivalent onboarding for Windows machines |
| [`[ad-setup.ps1](https://claude.ai/chat/AD-Setup)`](./AD-Setup) | Set up Active Directory after onboarding Windows DCs |