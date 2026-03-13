# 云服务器安全加固指南

> **重要提示**：本文档基于真实的服务器被攻击事件编写，包含完整的安全加固措施。

## 📋 目录

1. [初始系统配置](#初始系统配置)
2. [SSH 安全加固](#ssh-安全加固)
3. [防火墙配置](#防火墙配置)
4. [用户权限管理](#用户权限管理)
5. [安装入侵检测系统](#安装入侵检测系统)
6. [系统监控与日志](#系统监控与日志)
7. [定期安全检查](#定期安全检查)
8. [应急响应流程](#应急响应流程)

---

## 初始系统配置

### 1. 更新系统

```bash
# Ubuntu/Debian
apt update && apt upgrade -y
apt autoremove -y

# CentOS/RHEL
yum update -y
yum autoremove -y
```

### 2. 设置主机名

```bash
# 设置主机名
hostnamectl set-hostname your-server-name

# 编辑 hosts 文件
nano /etc/hosts
# 添加：
# 127.0.0.1 your-server-name
```

### 3. 配置时区

```bash
# 设置时区为中国
timedatectl set-timezone Asia/Shanghai

# 验证
timedatectl
```

### 4. 禁用不必要的服务

```bash
# 查看所有服务
systemctl list-unit-files --type=service

# 禁用不需要的服务（示例）
systemctl disable bluetooth.service
systemctl disable cups.service
```

---

## SSH 安全加固

### 1. 创建非 root 用户

```bash
# 创建新用户
adduser deploy

# 添加到 sudo 组
usermod -aG sudo deploy

# 设置强密码
passwd deploy
```

### 2. 配置 SSH 密钥认证

**在本地计算机上生成密钥：**

```bash
# 生成 SSH 密钥对
ssh-keygen -t ed25519 -C "your_email@example.com"

# 或使用 RSA（4096 位）
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**将公钥复制到服务器：**

```bash
# 方法 1：使用 ssh-copy-id
ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@your_server_ip

# 方法 2：手动复制
cat ~/.ssh/id_ed25519.pub
# 然后在服务器上：
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
# 粘贴公钥内容
chmod 600 ~/.ssh/authorized_keys
```

### 3. 加固 SSH 配置

```bash
# 备份原配置
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

# 编辑配置
nano /etc/ssh/sshd_config
```

**推荐的 SSH 配置：**

```bash
# 修改 SSH 端口（可选，但推荐）
Port 22222

# 禁用 root 登录
PermitRootLogin no

# 仅允许密钥认证
PubkeyAuthentication yes
PasswordAuthentication no
ChallengeResponseAuthentication no

# 禁用空密码
PermitEmptyPasswords no

# 限制登录用户
AllowUsers deploy

# 设置登录超时
LoginGraceTime 60

# 限制最大认证尝试次数
MaxAuthTries 3

# 禁用 X11 转发
X11Forwarding no

# 禁用 TCP 转发（如果不需要）
AllowTcpForwarding no

# 使用协议 2
Protocol 2

# 设置客户端活动检测
ClientAliveInterval 300
ClientAliveCountMax 2

# 禁用 DNS 反向解析（加快连接速度）
UseDNS no
```

**重启 SSH 服务：**

```bash
# 测试配置
sshd -t

# 重启服务
systemctl restart sshd

# 确保服务正常运行
systemctl status sshd
```

**⚠️ 重要提示：** 在断开当前 SSH 连接前，先用新配置测试登录！

```bash
# 保持当前连接，新开一个终端测试
ssh -p 22222 deploy@your_server_ip
```

---

## 防火墙配置

### 使用 UFW (Ubuntu/Debian)

```bash
# 安装 UFW
apt install ufw -y

# 设置默认策略
ufw default deny incoming
ufw default allow outgoing

# 允许 SSH（使用你修改后的端口）
ufw allow 22222/tcp

# 允许 HTTP 和 HTTPS
ufw allow 80/tcp
ufw allow 443/tcp

# 限制 SSH 连接速率（防止暴力破解）
ufw limit 22222/tcp

# 启用防火墙
ufw enable

# 查看状态
ufw status verbose
```

### 使用 firewalld (CentOS/RHEL)

```bash
# 安装 firewalld
yum install firewalld -y

# 启动服务
systemctl start firewalld
systemctl enable firewalld

# 添加 SSH 端口
firewall-cmd --permanent --add-port=22222/tcp

# 添加 HTTP/HTTPS
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https

# 移除默认 SSH 端口（如果修改了）
firewall-cmd --permanent --remove-service=ssh

# 重载配置
firewall-cmd --reload

# 查看规则
firewall-cmd --list-all
```

### 使用 iptables（高级）

```bash
# 清空现有规则
iptables -F
iptables -X

# 设置默认策略
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 允许本地回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 SSH（限制连接速率）
iptables -A INPUT -p tcp --dport 22222 -m state --state NEW -m recent --set
iptables -A INPUT -p tcp --dport 22222 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
iptables -A INPUT -p tcp --dport 22222 -j ACCEPT

# 允许 HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# 防止 ping 洪水攻击
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s -j ACCEPT

# 保存规则
# Ubuntu/Debian
apt install iptables-persistent -y
netfilter-persistent save

# CentOS/RHEL
service iptables save
```

---

## 用户权限管理

### 1. 配置 sudo 权限

```bash
# 编辑 sudoers 文件
visudo
```

**添加以下配置：**

```bash
# 要求 sudo 输入密码
Defaults timestamp_timeout=5

# 记录 sudo 命令
Defaults logfile=/var/log/sudo.log

# 限制用户只能执行特定命令（可选）
deploy ALL=(ALL) /usr/bin/systemctl, /usr/bin/apt, /usr/bin/nginx
```

### 2. 禁用不必要的用户

```bash
# 查看所有用户
cat /etc/passwd

# 锁定不需要的系统用户
usermod -L games
usermod -L news
```

### 3. 设置密码策略

```bash
# 安装密码质量检查工具
apt install libpam-pwquality -y

# 编辑配置
nano /etc/security/pwquality.conf
```

**推荐配置：**

```bash
# 最小密码长度
minlen = 12

# 至少包含一个小写字母
lcredit = -1

# 至少包含一个大写字母
ucredit = -1

# 至少包含一个数字
dcredit = -1

# 至少包含一个特殊字符
ocredit = -1

# 最多重复字符数
maxrepeat = 3
```

### 4. 设置密码过期策略

```bash
# 编辑登录配置
nano /etc/login.defs
```

**修改以下参数：**

```bash
PASS_MAX_DAYS   90    # 密码最长有效期
PASS_MIN_DAYS   7     # 密码最短使用期
PASS_WARN_AGE   14    # 密码过期前警告天数
```

---

## 安装入侵检测系统

### 1. 安装 Fail2Ban

```bash
# 安装
apt install fail2ban -y

# 创建本地配置
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# 编辑配置
nano /etc/fail2ban/jail.local
```

**Fail2Ban 配置：**

```ini
[DEFAULT]
# 封禁时间（秒）
bantime = 3600

# 查找时间窗口（秒）
findtime = 600

# 最大尝试次数
maxretry = 3

# 忽略的 IP（添加你的固定 IP）
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled = true
port = 22222
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 7200

[nginx-http-auth]
enabled = true
filter = nginx-http-auth
port = http,https
logpath = /var/log/nginx/error.log

[nginx-limit-req]
enabled = true
filter = nginx-limit-req
port = http,https
logpath = /var/log/nginx/error.log
```

**启动 Fail2Ban：**

```bash
# 启动服务
systemctl start fail2ban
systemctl enable fail2ban

# 查看状态
fail2ban-client status

# 查看 SSH 监狱状态
fail2ban-client status sshd
```

### 2. 安装 AIDE (高级入侵检测)

```bash
# 安装 AIDE
apt install aide -y

# 初始化数据库
aideinit

# 移动数据库
mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# 运行检查
aide --check

# 设置定时检查
crontab -e
# 添加：每天凌晨 2 点检查
0 2 * * * /usr/bin/aide --check | mail -s "AIDE Report" your_email@example.com
```

---

## 系统监控与日志

### 1. 配置系统日志

```bash
# 确保 rsyslog 正在运行
systemctl status rsyslog
systemctl enable rsyslog

# 配置日志轮转
nano /etc/logrotate.d/rsyslog
```

**日志轮转配置：**

```bash
/var/log/syslog
/var/log/auth.log
/var/log/kern.log
{
    rotate 7
    daily
    missingok
    notifempty
    compress
    delaycompress
    sharedscripts
    postrotate
        /usr/lib/rsyslog/rsyslog-rotate
    endscript
}
```

### 2. 监控登录活动

```bash
# 查看最近登录
last -20

# 查看失败的登录尝试
lastb -20

# 查看当前登录用户
w

# 查看登录历史
cat /var/log/auth.log | grep "Accepted"
```

### 3. 安装进程监控工具

```bash
# 安装 htop
apt install htop -y

# 安装 iotop（磁盘 I/O 监控）
apt install iotop -y

# 安装 nethogs（网络流量监控）
apt install nethogs -y
```

### 4. 配置邮件告警（可选）

```bash
# 安装 mailutils
apt install mailutils -y

# 配置 Postfix
dpkg-reconfigure postfix
# 选择 "Internet Site"

# 测试邮件发送
echo "Test email from server" | mail -s "Test" your_email@example.com
```

### 5. 监控磁盘空间

```bash
# 创建磁盘监控脚本
nano /usr/local/bin/disk-monitor.sh
```

**脚本内容：**

```bash
#!/bin/bash
THRESHOLD=80
EMAIL="your_email@example.com"

df -H | grep -vE '^Filesystem|tmpfs|cdrom' | awk '{ print $5 " " $1 }' | while read output;
do
  usage=$(echo $output | awk '{ print $1}' | cut -d'%' -f1)
  partition=$(echo $output | awk '{ print $2 }')
  if [ $usage -ge $THRESHOLD ]; then
    echo "Disk space alert: $partition is at ${usage}% on $(hostname)" | mail -s "Disk Space Alert" $EMAIL
  fi
done
```

```bash
# 设置执行权限
chmod +x /usr/local/bin/disk-monitor.sh

# 添加到 crontab（每小时检查一次）
crontab -e
# 添加：
0 * * * * /usr/local/bin/disk-monitor.sh
```

---

## 定期安全检查

### 1. 每日安全检查清单

```bash
# 创建每日检查脚本
nano /usr/local/bin/daily-security-check.sh
```

**脚本内容：**

```bash
#!/bin/bash
LOG_FILE="/var/log/security-check.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')

echo "=== Security Check - $DATE ===" >> $LOG_FILE

# 检查失败的登录尝试
echo "Failed login attempts:" >> $LOG_FILE
lastb -n 10 >> $LOG_FILE 2>&1

# 检查当前登录用户
echo -e "\nCurrent logged in users:" >> $LOG_FILE
w >> $LOG_FILE

# 检查可疑进程
echo -e "\nHigh CPU processes:" >> $LOG_FILE
ps aux --sort=-%cpu | head -10 >> $LOG_FILE

# 检查网络连接
echo -e "\nEstablished connections:" >> $LOG_FILE
netstat -tunap | grep ESTABLISHED >> $LOG_FILE 2>&1

# 检查最近修改的系统文件
echo -e "\nRecently modified files in /etc:" >> $LOG_FILE
find /etc -type f -mtime -1 -ls >> $LOG_FILE 2>&1

echo -e "\n=== End of Check ===\n" >> $LOG_FILE
```

```bash
# 设置执行权限
chmod +x /usr/local/bin/daily-security-check.sh

# 添加到 crontab（每天凌晨 3 点执行）
crontab -e
# 添加：
0 3 * * * /usr/local/bin/daily-security-check.sh
```

### 2. 检查开放端口

```bash
# 使用 netstat 检查
netstat -tunlp

# 使用 ss 检查（更快）
ss -tunlp

# 使用 nmap 扫描自己
apt install nmap -y
nmap -sT -O localhost
```

### 3. 检查可疑文件

```bash
# 查找 SUID 文件
find / -perm -4000 -type f 2>/dev/null

# 查找最近修改的文件
find /usr/bin /usr/sbin -type f -mtime -7 -ls

# 查找隐藏文件
find /tmp /var/tmp /dev/shm -name ".*" -type f

# 查找大文件（可能是日志或恶意文件）
find / -type f -size +100M 2>/dev/null
```

### 4. 检查系统完整性

```bash
# 运行 AIDE 检查
aide --check

# 检查关键文件的权限
ls -la /etc/passwd /etc/shadow /etc/group /etc/sudoers

# 验证软件包完整性（Debian/Ubuntu）
debsums -c

# 验证软件包完整性（CentOS/RHEL）
rpm -Va
```

### 5. 审计用户账户

```bash
# 列出所有用户
cat /etc/passwd

# 检查有 shell 的用户
cat /etc/passwd | grep -v "/nologin" | grep -v "/false"

# 检查 sudo 权限
cat /etc/sudoers
ls -la /etc/sudoers.d/

# 检查 SSH 授权密钥
find /home -name "authorized_keys" -exec ls -la  \;
find /root -name "authorized_keys" -exec ls -la {} \;
```

---

## 应急响应流程

### 当发现服务器被入侵时的处理步骤

#### 第一步：立即隔离

```bash
# 方案 1：断开网络（如果可以接受停机）
ifconfig eth0 down

# 方案 2：阻止所有出站连接
iptables -A OUTPUT -j DROP

# 方案 3：只允许你的 IP 访问
iptables -I INPUT 1 -s YOUR_IP_ADDRESS -j ACCEPT
iptables -A INPUT -j DROP
```

#### 第二步：保存证据

```bash
# 创建证据目录
mkdir -p /root/incident-$(date +%Y%m%d)
cd /root/incident-$(date +%Y%m%d)

# 保存当前进程
ps auxf > processes.txt

# 保存网络连接
netstat -tunap > network-connections.txt
ss -tunap > network-connections-ss.txt

# 保存登录信息
last -100 > login-history.txt
lastb -100 > failed-logins.txt
w > current-users.txt

# 保存定时任务
crontab -l > root-crontab.txt
cat /etc/crontab > etc-crontab.txt
ls -la /etc/cron.* > cron-dirs.txt

# 保存关键配置文件
cp /etc/profile /root/incident-$(date +%Y%m%d)/profile.backup
cp /etc/passwd /root/incident-$(date +%Y%m%d)/passwd.backup
cp /etc/shadow /root/incident-$(date +%Y%m%d)/shadow.backup
cp -r /etc/ssh /root/incident-$(date +%Y%m%d)/ssh-backup

# 查找最近修改的文件
find /etc -type f -mtime -7 -ls > recent-etc-changes.txt
find /usr/bin -type f -mtime -7 -ls > recent-bin-changes.txt
find /tmp -type f -mtime -1 -ls > recent-tmp-files.txt
```

#### 第三步：识别恶意代码

```bash
# 检查 /etc/profile 和其他启动脚本
cat /etc/profile | tail -50
cat /etc/bash.bashrc | tail -50
cat ~/.bashrc | tail -50

# 查找隐藏的可执行文件
find /usr/bin /usr/sbin -name ".*" -type f -executable

# 查找可疑进程
ps aux | grep -E "update|miner|crypto|xmrig"

# 检查网络连接到可疑 IP
netstat -tunap | grep ESTABLISHED
```

#### 第四步：清除恶意代码

```bash
# 1. 备份被感染的文件
cp /etc/profile /etc/profile.infected

# 2. 编辑并删除恶意代码
nano /etc/profile
# 删除类似这样的代码：
# while true
# do
# /usr/bin/.update startup &
# sleep 30
# done &

# 3. 查找并删除恶意文件
find /usr/bin -name ".*update*" -delete
find /tmp -name ".*" -type f -delete

# 4. 终止可疑进程
pkill -f "malicious_process_name"

# 5. 清理定时任务
crontab -e
# 删除可疑的定时任务
```

#### 第五步：修改所有密码和密钥

```bash
# 修改 root 密码
passwd root

# 修改所有用户密码
passwd deploy
passwd username

# 重新生成 SSH 主机密钥
rm /etc/ssh/ssh_host_*
dpkg-reconfigure openssh-server

# 清空并重新配置 authorized_keys
> ~/.ssh/authorized_keys
nano ~/.ssh/authorized_keys
# 只添加信任的公钥
```

#### 第六步：系统加固

```bash
# 按照本文档前面的章节进行完整的安全加固
# 1. SSH 安全加固
# 2. 防火墙配置
# 3. 安装 Fail2Ban
# 4. 配置监控和告警
```

#### 第七步：考虑重装系统

如果入侵严重或无法确定是否完全清除，建议：

```bash
# 1. 备份重要数据（确保数据未被感染）
# 2. 重装操作系统
# 3. 从干净的备份恢复数据
# 4. 按照本文档进行完整的安全加固
```

---

## 附加安全建议

### 1. 使用云服务商的安全组

```bash
# 在云服务商控制台配置安全组规则：
# - 只开放必要的端口（SSH、HTTP、HTTPS）
# - 限制 SSH 访问源 IP（如果有固定 IP）
# - 使用白名单而非黑名单策略
```

### 2. 启用 SELinux 或 AppArmor

**SELinux (CentOS/RHEL):**

```bash
# 检查状态
getenforce

# 启用 SELinux
nano /etc/selinux/config
# 设置 SELINUX=enforcing

# 重启系统
reboot
```

**AppArmor (Ubuntu/Debian):**

```bash
# 检查状态
aa-status

# 启用 AppArmor
systemctl enable apparmor
systemctl start apparmor

# 查看配置文件
ls /etc/apparmor.d/
```

### 3. 配置自动安全更新

**Ubuntu/Debian:**

```bash
# 安装 unattended-upgrades
apt install unattended-upgrades -y

# 配置自动更新
dpkg-reconfigure -plow unattended-upgrades

# 编辑配置
nano /etc/apt/apt.conf.d/50unattended-upgrades
```

**CentOS/RHEL:**

```bash
# 安装 yum-cron
yum install yum-cron -y

# 编辑配置
nano /etc/yum/yum-cron.conf
# 设置 apply_updates = yes

# 启动服务
systemctl enable yum-cron
systemctl start yum-cron
```

### 4. 使用 VPN 或堡垒机

```bash
# 建议架构：
# 本地 -> VPN/堡垒机 -> 内网服务器
#
# 优点：
# - 不直接暴露服务器 SSH 端口
# - 增加一层安全防护
# - 便于审计和管理
```

### 5. 定期备份

```bash
# 创建备份脚本
nano /usr/local/bin/backup.sh
```

**备份脚本示例：**

```bash
#!/bin/bash
BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d)
MYSQL_USER="root"
MYSQL_PASS="your_password"

# 创建备份目录
mkdir -p $BACKUP_DIR/$DATE

# 备份数据库
mysqldump -u$MYSQL_USER -p$MYSQL_PASS --all-databases > $BACKUP_DIR/$DATE/databases.sql

# 备份网站文件
tar -czf $BACKUP_DIR/$DATE/web.tar.gz /var/www/html

# 备份配置文件
tar -czf $BACKUP_DIR/$DATE/configs.tar.gz /etc/nginx /etc/mysql

# 删除 7 天前的备份
find $BACKUP_DIR -type d -mtime +7 -exec rm -rf {} \;

# 上传到远程存储（可选）
# rsync -avz $BACKUP_DIR/$DATE/ user@remote:/backup/
```

```bash
# 设置执行权限
chmod +x /usr/local/bin/backup.sh

# 添加到 crontab（每天凌晨 1 点备份）
crontab -e
# 添加：
0 1 * * * /usr/local/bin/backup.sh
```

---

## 常见攻击类型及防护

### 1. SSH 暴力破解

**特征：**
- `/var/log/auth.log` 中大量失败的登录尝试
- 来自不同 IP 的连续登录尝试

**防护措施：**
- 修改 SSH 默认端口
- 禁用密码登录，只使用密钥认证
- 安装 Fail2Ban
- 限制登录 IP 白名单

### 2. 挖矿木马

**特征：**
- CPU 使用率异常高（接近 100%）
- 存在名为 `xmrig`、`minerd`、`cryptonight` 等进程
- `/etc/profile` 或定时任务中有可疑脚本
- 网络连接到矿池地址

**防护措施：**
```bash
# 查找挖矿进程
ps aux | grep -E "xmrig|minerd|crypto|miner"

# 终止进程
pkill -9 xmrig

# 检查并清理启动脚本
nano /etc/profile
nano /etc/rc.local

# 检查定时任务
crontab -l
```

### 3. 后门程序

**特征：**
- `/usr/bin` 或 `/usr/sbin` 中的隐藏文件（以 `.` 开头）
- 异常的网络连接
- 系统文件被篡改

**防护措施：**
```bash
# 查找隐藏的可执行文件
find /usr/bin /usr/sbin -name ".*" -type f

# 使用 AIDE 检测文件完整性
aide --check

# 检查异常的网络连接
netstat -tunap | grep ESTABLISHED
```

### 4. DDoS 攻击

**特征：**
- 大量的网络连接
- 服务器响应缓慢
- 带宽占用异常

**防护措施：**
```bash
# 限制连接数（iptables）
iptables -A INPUT -p tcp --syn --dport 80 -m connlimit --connlimit-above 20 -j REJECT

# 使用 Nginx 限流
# 在 nginx.conf 中添加：
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
limit_req zone=one burst=20;

# 使用云服务商的 DDoS 防护服务
```

---

## 快速安全检查脚本

创建一个快速安全检查脚本，用于日常检查：

```bash
nano /usr/local/bin/quick-security-check.sh
```

**脚本内容：**

```bash
#!/bin/bash

echo "========================================="
echo "  Quick Security Check"
echo "  Date: $(date)"
echo "========================================="
echo ""

# 1. 检查当前登录用户
echo "[1] Current logged in users:"
w
echo ""

# 2. 检查最近的登录
echo "[2] Recent logins (last 10):"
last -10
echo ""

# 3. 检查失败的登录尝试
echo "[3] Failed login attempts (last 10):"
lastb -10 2>/dev/null || echo "No failed login attempts or lastb not available"
echo ""

# 4. 检查高 CPU 进程
echo "[4] Top 5 CPU consuming processes:"
ps aux --sort=-%cpu | head -6
echo ""

# 5. 检查网络连接
echo "[5] Established network connections:"
netstat -tunap 2>/dev/null | grep ESTABLISHED | head -10
echo ""

# 6. 检查开放端口
echo "[6] Listening ports:"
ss -tunlp 2>/dev/null | grep LISTEN
echo ""

# 7. 检查最近修改的系统文件
echo "[7] Recently modified files in /etc (last 24 hours):"
find /etc -type f -mtime -1 2>/dev/null | head -10
echo ""

# 8. 检查磁盘使用
echo "[8] Disk usage:"
df -h | grep -v tmpfs
echo ""

# 9. 检查可疑进程
echo "[9] Checking for suspicious processes:"
ps aux | grep -E "xmrig|minerd|crypto|\.update" | grep -v grep
if [ $? -ne 0 ]; then
    echo "No suspicious processes found"
fi
echo ""

# 10. 检查 Fail2Ban 状态
echo "[10] Fail2Ban status:"
if command -v fail2ban-client &> /dev/null; then
    fail2ban-client status 2>/dev/null || echo "Fail2Ban not running"
else
    echo "Fail2Ban not installed"
fi
echo ""

echo "========================================="
echo "  Check completed"
echo "========================================="
```

```bash
# 设置执行权限
chmod +x /usr/local/bin/quick-security-check.sh

# 运行检查
/usr/local/bin/quick-security-check.sh
```

---

## 总结

### 安全加固检查清单

完成以下所有项目以确保服务器安全：

#### 基础配置
- [ ] 系统已更新到最新版本
- [ ] 已设置正确的时区
- [ ] 已禁用不必要的系统服务

#### SSH 安全
- [ ] 已创建非 root 用户
- [ ] 已配置 SSH 密钥认证
- [ ] 已禁用 root 登录
- [ ] 已禁用密码登录
- [ ] 已修改 SSH 默认端口（可选）
- [ ] SSH 配置已测试并正常工作

#### 防火墙
- [ ] 已安装并配置防火墙（UFW/firewalld/iptables）
- [ ] 只开放必要的端口
- [ ] 已配置 SSH 连接速率限制

#### 用户管理
- [ ] 已配置 sudo 权限
- [ ] 已设置密码策略
- [ ] 已禁用不必要的系统用户

#### 入侵检测
- [ ] 已安装并配置 Fail2Ban
- [ ] 已安装 AIDE（可选）
- [ ] Fail2Ban 正在正常运行

#### 监控与日志
- [ ] 已配置日志轮转
- [ ] 已安装监控工具（htop、iotop、nethogs）
- [ ] 已配置磁盘空间监控
- [ ] 已配置邮件告警（可选）

#### 定期检查
- [ ] 已创建每日安全检查脚本
- [ ] 已配置定时任务执行安全检查
- [ ] 已创建快速安全检查脚本

#### 备份
- [ ] 已配置自动备份脚本
- [ ] 备份已测试并可恢复
- [ ] 已配置远程备份（推荐）

#### 其他
- [ ] 已配置云服务商安全组
- [ ] 已启用 SELinux/AppArmor（可选）
- [ ] 已配置自动安全更新
- [ ] 所有密码已修改为强密码

---

## 重要提醒

1. **定期更新**：每周至少检查一次系统更新
2. **监控日志**：定期查看 `/var/log/auth.log` 和 `/var/log/syslog`
3. **备份验证**：定期测试备份是否可以正常恢复
4. **密码管理**：使用强密码，定期更换
5. **最小权限原则**：只开放必要的端口和服务
6. **及时响应**：发现异常立即处理，不要拖延

---

## 参考资源

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Linux Security Guide](https://www.kernel.org/doc/html/latest/admin-guide/security.html)
- [Fail2Ban Documentation](https://www.fail2ban.org/)
- [UFW Documentation](https://help.ubuntu.com/community/UFW)

---

## 联系与支持

如果在安全加固过程中遇到问题：

1. 查看系统日志：`/var/log/syslog` 和 `/var/log/auth.log`
2. 检查服务状态：`systemctl status service_name`
3. 参考官方文档
4. 寻求专业安全团队帮助

---

**文档版本**：1.0
**最后更新**：2024-12-24
**适用系统**：Ubuntu 20.04+, Debian 10+, CentOS 7+, RHEL 7+

---

**免责声明**：本文档提供的安全建议仅供参考。实际部署时请根据具体环境和需求进行调整。作者不对因使用本文档导致的任何问题负责。
