# Cài OpenStack Yoga thủ công — Ubuntu 22.04

Hướng dẫn cài **OpenStack Yoga** trên **một node all-in-one**, hai dải mạng **mgmt** và **provider**. Mỗi bước gồm: làm gì → lệnh → giải thích ngắn.

**Cách đọc tài liệu**

- Khối `bash` (ví dụ dưới) = lệnh Linux — trên **GitHub** hoặc **Preview Markdown** trong Cursor/VS Code được **highlight tự động**, không dùng CSS trong README.
- Khối `ini`, `sql`, `python` = nội dung file cấu hình.

> **Giả định:** Hai NIC đã nhận **IP động (DHCP)** từ hạ tầng. Host **không** gán IP tĩnh trong tài liệu này. VM sau khi tạo cũng nhận IP **động** từ Neutron trên dải **provider** (`10.3.52.0/22`).

---

## Tổng quan nhanh

| Hạng mục | Giá trị lab |
|----------|----------------------------|
| Hostname | `controller` |
| OpenStack | Yoga (Cloud Archive) |
| **mgmt** — API, DB, MQ | IP **DHCP** trên `ens160` → biến `$MGMT_IP` |
| **provider** — VM, floating | Dải **`10.3.52.0/22`** · NIC `ens192` → `br-ex` |
| Region | `RegionOne` |

### Hai dải mạng

```mermaid
flowchart TB
  subgraph mgmt["Mgmt — DHCP ens160"]
    A[Admin / CLI / Horizon]
    B[Keystone · Nova API · Neutron API · DB · RabbitMQ]
    A --> B
  end

  subgraph node["Node controller"]
    B
    C[br-ex + OVS]
  end

  subgraph prov["Provider 10.3.52.0/22 — DHCP ens192"]
    D[LAN / Internet]
    C --> D
  end

  VM[Máy ảo] -->|VXLAN nội bộ| C
  VM -->|Floating IP| C
```

| Dải | Dùng cho | Không làm |
|-----|----------|-----------|
| **mgmt** | Endpoint API, `my_ip`, `bind_host`, MariaDB, VNC — IP lấy từ DHCP | Gắn `ens160` vào `br-ex` |
| **provider** | Flat external, **DHCP** cấp IP cho VM trong `10.3.52.0/22` | Chạy API OpenStack trên NIC này |

### Lộ trình cài (checklist)

- [ ] **A.** Chuẩn bị host + repo  
- [ ] **B.** MariaDB, RabbitMQ, Memcached  
- [ ] **C.** Keystone  
- [ ] **D.** Glance → Placement → Nova  
- [ ] **E.** Neutron + `br-ex`  
- [ ] **F.** Horizon (tùy chọn) + kiểm tra + tạo VM  

### Mật khẩu & biến (đặt một lần, dùng xuyên suốt)

| Biến | Ví dụ | Ghi chú |
|------|-------|---------|
| `ADMIN_PASS` | `Admin@123` | User admin Keystone |
| `KEYSTONE_DBPASS` | `…` | DB user `keystone` |
| `GLANCE_DBPASS` / `GLANCE_PASS` | `…` | DB + user dịch vụ |
| `NOVA_DBPASS` / `NOVA_PASS` | `…` | DB + user dịch vụ |
| `NEUTRON_DBPASS` / `NEUTRON_PASS` | `…` | DB + user dịch vụ |
| `PLACEMENT_DBPASS` / `PLACEMENT_PASS` | `…` | DB + user dịch vụ |
| `RABBIT_PASS` | `…` | RabbitMQ user `openstack` |
| `METADATA_SECRET` | `…` | Khớp Nova ↔ Neutron metadata |
| `NIC_MGMT` / `NIC_PROVIDER` | `ens160` / `ens192` | Tên card — đổi nếu máy bạn khác |
| `PROVIDER_CIDR` | `10.3.52.0/22` | Subnet Neutron cho VM provider |

### Lấy IP động của host (chạy trước mọi bước cài)

```bash
export NIC_MGMT=ens160
export NIC_PROVIDER=ens192
export PROVIDER_CIDR=10.3.52.0/22

# IP mgmt do DHCP cấp — dùng xuyên suốt file cấu hình
export MGMT_IP=$(ip -4 addr show dev "$NIC_MGMT" | awk '/inet / {print $2}' | cut -d/ -f1)
export MGMT_CIDR=$(ip -4 addr show dev "$NIC_MGMT" | awk '/inet / {print $2}')

echo "MGMT_IP=$MGMT_IP  MGMT_CIDR=$MGMT_CIDR"
ip -br -4 addr show dev "$NIC_MGMT" dev "$NIC_PROVIDER"
```

| Biến | Nguồn | Dùng cho |
|------|--------|----------|
| `$MGMT_IP` | DHCP trên `ens160` | Endpoint, `bind_host`, `my_ip`, `OS_AUTH_URL` |
| `$PROVIDER_CIDR` | Dải provider cố định | Subnet external, pool cấp IP cho VM |

Sau khi Keystone bootstrap, thêm vào `~/.bashrc` (dùng IP mgmt **lúc đó**):

```bash
export OS_USERNAME=admin
export OS_PASSWORD=ADMIN_PASS
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=http://${MGMT_IP}:5000/v3
export OS_IDENTITY_API_VERSION=3
```

> `OS_AUTH_URL` luôn trỏ IP **mgmt** (`${MGMT_IP}`).

---

## A. Chuẩn bị host

**Mục tiêu:** Máy ảo hóa được, hostname ổn định. Hai NIC **đã nhận IP qua DHCP** (chạy block **Lấy IP động của host** ở trên trước).

### A.1 Phần cứng & KVM

| Thành phần | Lab |
|------------|-----|
| CPU / RAM / Disk | 4 vCPU · 8 GB+ RAM · 40 GB+ |
| NIC | 2 (mgmt + provider) |

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo    # > 0 nếu CPU hỗ trợ ảo hóa

sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients \
  bridge-utils cpu-checker chrony curl software-properties-common
sudo kvm-ok
```

| Gói | Vai trò |
|-----|---------|
| `qemu-kvm` | Hypervisor cho Nova |
| `libvirt-*` | Quản lý VM |
| `chrony` | Đồng bộ giờ (token Keystone lỗi nếu lệch giờ) |

### A.2 Hostname & hosts

```bash
sudo hostnamectl set-hostname controller

# Ghi IP mgmt hiện tại (DHCP) vào hosts — chạy lại nếu IP đổi sau reboot
grep -q '[[:space:]]controller$' /etc/hosts && \
  sudo sed -i "s/^[0-9.]*[[:space:]]*controller$/${MGMT_IP} controller/" /etc/hosts || \
  echo "${MGMT_IP} controller" | sudo tee -a /etc/hosts
```

| NIC | Cấp IP | Vai trò |
|-----|--------|---------|
| `ens160` | DHCP (mgmt) | API, DB — **không** gắn `br-ex` |
| `ens192` | DHCP (provider `/22`) | Uplink `br-ex` ở bước **E** — host chỉ cần link L2 |

### A.3 Repository OpenStack Yoga

```bash
sudo add-apt-repository -y cloud-archive:yoga
sudo apt update && sudo apt dist-upgrade -y   # reboot nếu kernel đổi
sudo apt install -y python3-openstackclient
sudo systemctl enable --now chrony
```

**Lab:** `sudo ufw disable` — production nên mở port 5000, 8774, 9696, 9292, 6080…

---

## B. Hạ tầng nền (DB · Message queue · Cache)

**Mục tiêu:** MariaDB, RabbitMQ, Memcached — các dịch vụ OpenStack phụ thuộc.

### B.1 MariaDB

```bash
sudo apt install -y mariadb-server python3-pymysql
sudo mysql_secure_installation
```

Tạo file cấu hình MariaDB (dùng `$MGMT_IP` sau khi DHCP):

```bash
sudo tee /etc/mysql/mariadb.conf.d/99-openstack.cnf <<EOF
[mysqld]
bind-address = ${MGMT_IP}
default-storage-engine = innodb
innodb_file_per_table = on
max_connections = 4096
character-set-server = utf8
collation-server = utf8_general_ci
EOF

sudo systemctl enable --now mariadb
```

Tạo database (một lần trong `mysql -u root -p`):

```sql
CREATE DATABASE keystone;
GRANT ALL ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'KEYSTONE_DBPASS';

CREATE DATABASE glance;
GRANT ALL ON glance.* TO 'glance'@'localhost' IDENTIFIED BY 'GLANCE_DBPASS';

CREATE DATABASE nova_api;
GRANT ALL ON nova_api.* TO 'nova'@'localhost' IDENTIFIED BY 'NOVA_DBPASS';
CREATE DATABASE nova;
GRANT ALL ON nova.* TO 'nova'@'localhost' IDENTIFIED BY 'NOVA_DBPASS';
CREATE DATABASE nova_cell0;
GRANT ALL ON nova_cell0.* TO 'nova'@'localhost' IDENTIFIED BY 'NOVA_DBPASS';

CREATE DATABASE placement;
GRANT ALL ON placement.* TO 'placement'@'localhost' IDENTIFIED BY 'PLACEMENT_DBPASS';

CREATE DATABASE neutron;
GRANT ALL ON neutron.* TO 'neutron'@'localhost' IDENTIFIED BY 'NEUTRON_DBPASS';

FLUSH PRIVILEGES;
```

| Database | Dịch vụ |
|----------|---------|
| `keystone` | Identity |
| `glance` | Image |
| `nova*` | Compute |
| `placement` | Inventory tài nguyên |
| `neutron` | Network |

### B.2 RabbitMQ

```bash
sudo apt install -y rabbitmq-server
sudo rabbitmqctl add_user openstack RABBIT_PASS
sudo rabbitmqctl set_permissions openstack ".*" ".*" ".*"
sudo systemctl enable rabbitmq-server
```

Nova/Neutron/Glance dùng `transport_url` dạng `rabbit://openstack:RABBIT_PASS@localhost:5672/`.

### B.3 Memcached

```bash
sudo apt install -y memcached python3-memcache
```

```bash
sudo sed -i "s/^-m .*/-m 1024/" /etc/memcached.conf
sudo sed -i "s/^-l .*/-l ${MGMT_IP}/" /etc/memcached.conf
sudo systemctl enable --now memcached
```

---

## C. Keystone (identity)

**Mục tiêu:** Xác thực, catalog endpoint — mọi dịch vụ khác đăng ký tại đây.

```bash
sudo apt install -y keystone apache2 libapache2-mod-wsgi-py3
```

<details>
<summary><strong>C.1</strong> — Cấu hình <code>keystone.conf</code></summary>

```bash
sudo openstack-config-set --section database --option connection \
  "mysql+pymysql://keystone:KEYSTONE_DBPASS@localhost/keystone"
sudo openstack-config-set --section token --option provider fernet
sudo openstack-config-set --section token --option key_repository /etc/keystone/fernet-keys/
sudo openstack-config-set --section credential --option key_repository /etc/keystone/credential-keys/
sudo openstack-config-set --section credential --option token_provider fernet
```

| Mục | Ý nghĩa |
|-----|---------|
| `database` | Kết nối MariaDB |
| `fernet` | Token mã hóa (khuyến nghị) |

</details>

```bash
sudo keystone-manage db_sync
sudo keystone-manage fernet_setup
sudo keystone-manage credential_setup

sudo keystone-manage bootstrap --bootstrap-password ADMIN_PASS \
  --bootstrap-admin-url http://${MGMT_IP}:5000/v3/ \
  --bootstrap-internal-url http://${MGMT_IP}:5000/v3/ \
  --bootstrap-public-url http://${MGMT_IP}:5000/v3/ \
  --bootstrap-region-id RegionOne

sudo sed -i 's/#ServerName www.example.com/ServerName controller/' /etc/apache2/apache2.conf
sudo a2ensite keystone
sudo systemctl enable --now apache2
```

Apache lắng nghe **5000**, chạy WSGI Keystone (`/etc/apache2/sites-available/keystone.conf`).

```bash
source ~/.bashrc    # sau khi đã export OS_*
openstack token issue
openstack project create --domain default --description "Service Project" service
```

Tạo user dịch vụ (lặp cho từng service):

```bash
openstack user create --domain default --password GLANCE_PASS glance
openstack role add --project service --user glance admin
# Tương tự: nova, neutron, placement
```

---

## D. Glance · Placement · Nova

Mỗi dịch vụ theo cùng một quy trình:

1. `apt install`  
2. Sửa `*.conf` (DB + Keystone + IP mgmt)  
3. `*-manage db_sync`  
4. Đăng ký endpoint Keystone  
5. `systemctl enable --now`  

### D.1 Glance (image) — port 9292

```bash
sudo apt install -y glance
sudo mkdir -p /var/lib/glance/images
sudo chown glance:glance /var/lib/glance/images
```

<details>
<summary><strong>D.1</strong> — <code>glance-api.conf</code> (tóm tắt)</summary>

```bash
# Database
sudo openstack-config-set --section database --option connection \
  "mysql+pymysql://glance:GLANCE_DBPASS@localhost/glance"

# Keystone (project service, user glance)
sudo openstack-config-set --section keystone_authtoken --option www_authenticate_uri http://${MGMT_IP}:5000
sudo openstack-config-set --section keystone_authtoken --option auth_url http://${MGMT_IP}:5000
sudo openstack-config-set --section keystone_authtoken --option memcached_servers localhost:11211
sudo openstack-config-set --section keystone_authtoken --option auth_type password
sudo openstack-config-set --section keystone_authtoken --option project_domain_name Default
sudo openstack-config-set --section keystone_authtoken --option user_domain_name Default
sudo openstack-config-set --section keystone_authtoken --option project_name service
sudo openstack-config-set --section keystone_authtoken --option username glance
sudo openstack-config-set --section keystone_authtoken --option password GLANCE_PASS

# Lưu image local
sudo openstack-config-set --section glance_store --option stores file,http
sudo openstack-config-set --section glance_store --option default_store file
sudo openstack-config-set --section glance_store --option filesystem_store_datadir /var/lib/glance/images/

sudo openstack-config-set --section DEFAULT --option bind_host ${MGMT_IP}
```

</details>

```bash
openstack service create --name glance --description "OpenStack Image" image
openstack endpoint create --region RegionOne image public   http://${MGMT_IP}:9292
openstack endpoint create --region RegionOne image internal http://${MGMT_IP}:9292
openstack endpoint create --region RegionOne image admin    http://${MGMT_IP}:9292

sudo glance-manage db_sync
sudo systemctl enable --now glance-api
```

---

### D.2 Placement (inventory) — port 8778

```bash
sudo apt install -y placement-api
```

<details>
<summary><strong>D.2</strong> — <code>placement.conf</code></summary>

```bash
sudo openstack-config-set --section placement_database --option connection \
  "mysql+pymysql://placement:PLACEMENT_DBPASS@localhost/placement"
sudo openstack-config-set --section api --option auth_strategy keystone
# keystone_authtoken: auth_url, project_name service, username placement, password PLACEMENT_PASS
```

</details>

```bash
openstack service create --name placement --description "Placement API" placement
openstack endpoint create --region RegionOne placement public   http://${MGMT_IP}:8778
openstack endpoint create --region RegionOne placement internal http://${MGMT_IP}:8778
openstack endpoint create --region RegionOne placement admin    http://${MGMT_IP}:8778

sudo placement-manage db sync
sudo systemctl restart apache2
```

---

### D.3 Nova (compute) — port 8774

```bash
sudo apt install -y nova-api nova-conductor nova-scheduler nova-novncproxy nova-compute
```

<details>
<summary><strong>D.3</strong> — <code>nova.conf</code> — các option quan trọng</summary>

```bash
# DB
sudo openstack-config-set --section database --option connection \
  "mysql+pymysql://nova:NOVA_DBPASS@localhost/nova_api"
sudo openstack-config-set --section api_database --option connection \
  "mysql+pymysql://nova:NOVA_DBPASS@localhost/nova_api"

# Rabbit + IP mgmt
sudo openstack-config-set --section DEFAULT --option transport_url \
  "rabbit://openstack:RABBIT_PASS@localhost:5672/"
sudo openstack-config-set --section DEFAULT --option my_ip ${MGMT_IP}

# Placement client
sudo openstack-config-set --section placement --option auth_url http://${MGMT_IP}:5000/v3
sudo openstack-config-set --section placement --option username placement
sudo openstack-config-set --section placement --option password PLACEMENT_PASS
sudo openstack-config-set --section placement --option project_name service

# Keystone (user nova) + Glance + VNC trên mgmt
sudo openstack-config-set --section keystone_authtoken --option auth_url http://${MGMT_IP}:5000/v3
sudo openstack-config-set --section keystone_authtoken --option username nova
sudo openstack-config-set --section keystone_authtoken --option password NOVA_PASS
sudo openstack-config-set --section keystone_authtoken --option project_name service
sudo openstack-config-set --section glance --option api_servers http://${MGMT_IP}:9292
sudo openstack-config-set --section vnc --option server_listen ${MGMT_IP}
sudo openstack-config-set --section vnc --option server_proxyclient_address ${MGMT_IP}
```

| Option | Vai trò |
|--------|---------|
| `my_ip` | IP mgmt — metadata & RPC |
| `transport_url` | RabbitMQ |
| `placement/*` | Scheduler biết CPU/RAM còn bao nhiêu |
| `vnc/*` | Console VM qua mgmt |

</details>

```bash
openstack service create --name nova --description "OpenStack Compute" compute
openstack endpoint create --region RegionOne compute public   http://${MGMT_IP}:8774/v2.1
openstack endpoint create --region RegionOne compute internal http://${MGMT_IP}:8774/v2.1
openstack endpoint create --region RegionOne compute admin    http://${MGMT_IP}:8774/v2.1

sudo nova-manage api_db sync
sudo nova-manage cell_v2 map_cell0
sudo nova-manage cell_v2 create_cell --name=cell1 --verbose
sudo nova-manage db sync
sudo nova-manage cell_v2 discover_hosts --verbose

sudo systemctl enable --now nova-api nova-scheduler nova-conductor nova-novncproxy nova-compute
```

---

## E. Neutron (mạng mgmt + provider)

**Mục tiêu:** Mạng tenant (VXLAN) + mạng provider (flat qua `br-ex`).

```bash
sudo apt install -y neutron-server neutron-plugin-ml2 \
  neutron-openvswitch-agent neutron-l3-agent neutron-metadata-agent
```

### E.1 Cấu hình chính

<details>
<summary><strong>E.1a</strong> — <code>neutron.conf</code></summary>

```bash
sudo openstack-config-set --section database --option connection \
  "mysql+pymysql://neutron:NEUTRON_DBPASS@localhost/neutron"
sudo openstack-config-set --section DEFAULT --option core_plugin ml2
sudo openstack-config-set --section DEFAULT --option transport_url \
  "rabbit://openstack:RABBIT_PASS@localhost:5672/"
sudo openstack-config-set --section DEFAULT --option bind_host ${MGMT_IP}
# keystone_authtoken: user neutron, project service, auth_url http://${MGMT_IP}:5000/v3
# [nova]: username nova, password NOVA_PASS — đồng bộ port với Nova
```

</details>

<details>
<summary><strong>E.1b</strong> — <code>ml2_conf.ini</code> (ML2)</summary>

```bash
sudo openstack-config-set --section ml2 --option type_drivers flat,vlan,vxlan
sudo openstack-config-set --section ml2 --option tenant_network_types vxlan
sudo openstack-config-set --section ml2 --option mechanism_drivers openvswitch,l2population
sudo openstack-config-set --section ml2_type_flat --option flat_networks provider
sudo openstack-config-set --section ml2_type_vxlan --option vni_ranges 1:1000
```

| Tham số | Ý nghĩa |
|---------|---------|
| `tenant_network_types vxlan` | Mạng private overlay |
| `flat_networks provider` | Tên physical network cho provider |

</details>

<details>
<summary><strong>E.1c</strong> — <code>openvswitch_agent.ini</code> + L3 + metadata</summary>

```bash
# OVS: provider → br-ex, tunnel endpoint = IP mgmt
sudo openstack-config-set --section ovs --option bridge_mappings provider:br-ex
sudo openstack-config-set --section ovs --option local_ip ${MGMT_IP}
sudo openstack-config-set --section agent --option tunnel_types vxlan

# metadata_agent.ini
sudo openstack-config-set --section DEFAULT --option nova_metadata_host ${MGMT_IP} \
  --config-file /etc/neutron/metadata_agent.ini
sudo openstack-config-set --section DEFAULT --option metadata_proxy_shared_secret METADATA_SECRET \
  --config-file /etc/neutron/metadata_agent.ini
```

Trong **`nova.conf`** (cùng `METADATA_SECRET`):

```bash
sudo openstack-config-set --section neutron --option url http://${MGMT_IP}:9696
sudo openstack-config-set --section neutron --option service_metadata_proxy true
sudo openstack-config-set --section neutron --option metadata_proxy_shared_secret METADATA_SECRET
```

</details>

### E.2 Bridge provider (`br-ex`)

Chỉ gắn NIC **provider** (`ens192`), không đụng **mgmt** (`ens160`).

```bash
sudo ovs-vsctl add-br br-ex
sudo ovs-vsctl add-port br-ex ens192
sudo ip link set br-ex up
# Không gán IP tĩnh trên br-ex — IP VM do Neutron DHCP trên provider-net
```

```text
VM ── vxlan ── br-int ── router ── br-ex ── ens192 ── LAN provider
API / CLI ───────────────────── ens160 (mgmt) ────────────────────
```

### E.3 Đăng ký & khởi động

```bash
openstack service create --name neutron --description "OpenStack Networking" network
openstack endpoint create --region RegionOne network public   http://${MGMT_IP}:9696
openstack endpoint create --region RegionOne network internal http://${MGMT_IP}:9696
openstack endpoint create --region RegionOne network admin    http://${MGMT_IP}:9696

sudo neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head

sudo systemctl enable --now neutron-server neutron-openvswitch-agent \
  neutron-l3-agent neutron-metadata-agent
sudo systemctl restart nova-api nova-compute
```

---

## F. Horizon & kiểm tra

### F.1 Horizon (tùy chọn)

```bash
sudo apt install -y openstack-dashboard
```

```bash
sudo sed -i "s/^OPENSTACK_HOST.*/OPENSTACK_HOST = \"${MGMT_IP}\"/" \
  /etc/openstack-dashboard/local_settings.py
sudo sed -i "s|^OPENSTACK_KEYSTONE_URL.*|OPENSTACK_KEYSTONE_URL = \"http://${MGMT_IP}:5000/v3\"|" \
  /etc/openstack-dashboard/local_settings.py

sudo systemctl reload apache2
# Trình duyệt: http://${MGMT_IP}/horizon
```

### F.2 Kiểm tra dịch vụ

```bash
openstack service list
openstack compute service list      # nova-compute → up
openstack network agent list        # OVS, L3, metadata → up
```

### F.3 Tạo mạng & VM (IP động trên provider)

Neutron **DHCP** cấp IP cho VM trong dải `10.3.52.0/22` (cùng kiểu cấp động như mạng provider vật lý).

```bash
# Gateway: lấy từ route mặc định trên NIC provider (hoặc điền tay theo router lab)
export PROVIDER_GW=$(ip -4 route show dev "$NIC_PROVIDER" | awk '/default/ {print $3}')
echo "PROVIDER_GW=$PROVIDER_GW"

openstack network create --share --external \
  --provider-physical-network provider \
  --provider-network-type flat provider-net

openstack subnet create --network provider-net \
  --subnet-range "$PROVIDER_CIDR" \
  --gateway "$PROVIDER_GW" \
  --dhcp \
  --allocation-pool start=10.3.52.100,end=10.3.55.250 \
  --dns-nameserver 8.8.8.8 \
  provider-subnet

# Private (VXLAN) — DHCP nội bộ (tùy chọn)
openstack network create private-net
openstack subnet create --network private-net \
  --subnet-range 172.25.0.0/24 --dhcp private-subnet

openstack security group rule create --proto icmp default
openstack security group rule create --proto tcp --dst-port 22 default

wget -q https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
openstack image create "Ubuntu-22.04" --file jammy-server-cloudimg-amd64.img \
  --disk-format qcow2 --container-format bare --public
openstack flavor create --ram 512 --disk 1 --vcpus 1 m1.tiny

# VM gắn thẳng provider-net → nhận IP động trong 10.3.52.0/22
openstack server create --flavor m1.tiny --image Ubuntu-22.04 \
  --network provider-net demo-vm

openstack port list --server demo-vm -c fixed_ips
```

| Cách | Kết quả |
|------|---------|
| `--network provider-net` | VM nhận **một IP DHCP** trong pool provider |
| Private + router (tùy chọn) | VM nội bộ VXLAN; ra ngoài qua router SNAT / floating IP |

> Điều chỉnh `--allocation-pool` và `--gateway` cho khớp DHCP/router thật. API OpenStack và CLI vẫn dùng **`$MGMT_IP`**.

---

## G. Xử lý sự cố

| Triệu chứng | Kiểm tra |
|-------------|----------|
| `token issue` 401 | `OS_*`, `chrony`, `ADMIN_PASS` |
| `nova-compute` down | `journalctl -u nova-compute`, `kvm-ok` |
| VM không IP | Subnet có `--dhcp`; metadata agent **up**; `METADATA_SECRET` khớp |
| Không ping floating IP | `ovs-vsctl show` · `br-ex` có `ens192` · security group |
| DB denied | Password trong `*.conf` = MariaDB |

```bash
sudo journalctl -u nova-compute -n 50 --no-pager
sudo journalctl -u neutron-server -n 50 --no-pager
sudo ovs-vsctl show
```

---

## H. Mở rộng nhiều node

| Node | Cài thêm | IP quan trọng |
|------|----------|----------------|
| Controller | API, DB, MQ | `bind_host` / endpoint = mgmt controller |
| Compute | `nova-compute`, `neutron-openvswitch-agent` | `my_ip`, `local_ip` = mgmt compute |
| Network | `br-ex` trên mỗi node có uplink provider | Cùng tên `provider` trong ML2 |

---

## Phụ lục

### Port dịch vụ (trên mgmt)

| Dịch vụ | Port |
|---------|------|
| Keystone | 5000 |
| Glance | 9292 |
| Nova | 8774 |
| Neutron | 9696 |
| Placement | 8778 |
| noVNC | 6080 |

### Công thức `keystone_authtoken` (mọi dịch vụ)

Các file `*-api.conf` / `nova.conf` / `neutron.conf` đều cần block tương tự:

- `auth_url` = `http://${MGMT_IP}:5000/v3`  
- `project_name` = `service`  
- `username` / `password` = user dịch vụ tương ứng  
- `memcached_servers` = `localhost:11211`  

---

*Tài liệu lab — OpenStack Yoga, Ubuntu 22.04. IP host qua DHCP (`$MGMT_IP`); VM trên provider qua Neutron DHCP. Đổi tên NIC, pool, gateway và mật khẩu theo môi trường thật.*
