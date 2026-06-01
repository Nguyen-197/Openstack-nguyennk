# Cài OpenStack Yoga thủ công — Ubuntu 22.04

Hướng dẫn cài **OpenStack Yoga** trên **một node all-in-one**, hai dải mạng **mgmt** và **provider**. Mỗi bước gồm: làm gì → lệnh → giải thích ngắn.

**Cách đọc tài liệu**

- Tài liệu dùng **Markdown thuần** (không HTML, không CSS).
- Khối `bash` = lệnh Linux; khối `ini` / `sql` = file cấu hình.
- Sửa `*.conf` bằng `crudini` (`sudo apt install crudini`) hoặc mở file sửa tay.

> **IP lab:** mgmt `10.20.13.56/24` (`eth1`) · provider `10.3.54.179/22` (`eth0`). VM trên provider-net nhận IP **động** (Neutron DHCP) trong `10.3.52.0/22`.

---

## Tổng quan nhanh

| Hạng mục | Giá trị lab |
|----------|----------------------------|
| Hostname | `controller` |
| OpenStack | Yoga (Cloud Archive) |
| **mgmt** — API, DB, MQ | `10.20.13.56/24` · `eth1` |
| **provider** — VM | `10.3.54.179/22` · `eth0` → `br-ex` · subnet `10.3.52.0/22` |
| Region | `RegionOne` |

### Hai dải mạng

```mermaid
flowchart TB
  subgraph mgmt["Mgmt 10.20.13.56 eth1"]
    A[Admin / CLI / Horizon]
    B[Keystone · Nova API · Neutron API · DB · RabbitMQ]
    A --> B
  end

  subgraph node["Node controller"]
    B
    C[br-ex + OVS]
  end

  subgraph prov["Provider 10.3.52.0/22 eth0"]
    D[LAN / Internet]
    C --> D
  end

  VM[Máy ảo] -->|VXLAN nội bộ| C
  VM -->|Floating IP| C
```

| Dải | Dùng cho | Không làm |
|-----|----------|-----------|
| **mgmt** | API, `my_ip`, `bind_host`, DB — `10.20.13.56` | Gắn `eth1` vào `br-ex` |
| **provider** | Flat external, **DHCP** cấp IP cho VM trong `10.3.52.0/22` | Chạy API OpenStack trên NIC này |

### Lộ trình cài (checklist)

- [ ] **A.** Chuẩn bị host + repo  
- [ ] **B.** MariaDB, RabbitMQ, Memcached  
- [ ] **C.** Keystone  
- [ ] **D.** Glance → Placement → Nova  
- [ ] **E.** Neutron + `br-ex`  
- [ ] **F.** Horizon (tùy chọn) + kiểm tra + tạo VM  

### Mật khẩu lab (thay bằng giá trị thật)

| Mật khẩu | Ghi chú |
|----------|---------|
| `ADMIN_PASS` | User admin Keystone |
| `KEYSTONE_DBPASS` | DB `keystone` |
| `GLANCE_DBPASS` / `GLANCE_PASS` | DB + user Glance |
| `NOVA_DBPASS` / `NOVA_PASS` | DB + user Nova |
| `NEUTRON_DBPASS` / `NEUTRON_PASS` | DB + user Neutron |
| `PLACEMENT_DBPASS` / `PLACEMENT_PASS` | DB + user Placement |
| `RABBIT_PASS` | RabbitMQ |
| `METADATA_SECRET` | Khớp Nova ↔ Neutron |

Sau khi Keystone bootstrap, thêm vào `~/.bashrc`:

```bash
export OS_USERNAME=admin
export OS_PASSWORD=ADMIN_PASS
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=http://10.20.13.56:5000/v3
export OS_IDENTITY_API_VERSION=3
```

> `OS_AUTH_URL` trỏ IP mgmt `10.20.13.56`.

---

## A. Chuẩn bị host

**Mục tiêu:** Máy ảo hóa được, hostname ổn định. NIC mgmt `10.20.13.56`, provider `10.3.54.179`.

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

grep -q '[[:space:]]controller$' /etc/hosts && \
  sudo sed -i 's/^[0-9.]*[[:space:]]*controller$/10.20.13.56 controller/' /etc/hosts || \
  echo '10.20.13.56 controller' | sudo tee -a /etc/hosts
```

| NIC | IP | Vai trò |
|-----|-----|---------|
| `eth1` | `10.20.13.56/24` | mgmt — API, DB |
| `eth0` | `10.3.54.179/22` | provider — `br-ex` ở bước **E** |

### A.3 Repository OpenStack Yoga

```bash
sudo add-apt-repository -y cloud-archive:yoga
sudo apt update && sudo apt dist-upgrade -y   # reboot nếu kernel đổi
sudo apt install -y python3-openstackclient crudini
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

Tạo file cấu hình MariaDB (dùng `10.20.13.56` sau khi DHCP):

```bash
sudo tee /etc/mysql/mariadb.conf.d/99-openstack.cnf <<EOF
[mysqld]
bind-address = 10.20.13.56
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
sudo sed -i "s/^-l .*/-l 10.20.13.56/" /etc/memcached.conf
sudo systemctl enable --now memcached
```

---

## C. Keystone (identity)

**Mục tiêu:** Xác thực, catalog endpoint — mọi dịch vụ khác đăng ký tại đây.

```bash
sudo apt install -y keystone apache2 libapache2-mod-wsgi-py3
```


#### C.1 — Cấu hình `/etc/keystone/keystone.conf`

Chỉ cần hai mục (theo tài liệu OpenStack Yoga):

```ini
[database]
connection = mysql+pymysql://keystone:KEYSTONE_DBPASS@localhost/keystone

[token]
provider = fernet
```

```bash
# Bắt buộc trước khi dùng crudini (hoặc bỏ qua và sửa file ini ở trên bằng nano/vi)
sudo apt update
sudo apt install -y crudini

sudo crudini --set /etc/keystone/keystone.conf database connection \
  "mysql+pymysql://keystone:KEYSTONE_DBPASS@localhost/keystone"
sudo crudini --set /etc/keystone/keystone.conf token provider fernet
```

```bash
sudo -u keystone keystone-manage db_sync
sudo keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
sudo keystone-manage credential_setup --keystone-user keystone --keystone-group keystone

sudo keystone-manage bootstrap --bootstrap-password ADMIN_PASS \
  --bootstrap-admin-url http://10.20.13.56:5000/v3/ \
  --bootstrap-internal-url http://10.20.13.56:5000/v3/ \
  --bootstrap-public-url http://10.20.13.56:5000/v3/ \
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
openstack user create --domain default --password NOVA_PASS nova
openstack role add --project service --user nova admin
openstack user create --domain default --password NEUTRON_PASS neutron
openstack role add --project service --user neutron admin
openstack user create --domain default --password PLACEMENT_PASS placement
openstack role add --project service --user placement admin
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


#### D.1 — `glance-api.conf` (tóm tắt)

```bash
# Database
sudo crudini --set /etc/glance/glance-api.conf database connection "mysql+pymysql://glance:GLANCE_DBPASS@localhost/glance"

# Keystone (project service, user glance)
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken www_authenticate_uri "http://10.20.13.56:5000"
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken memcached_servers "localhost:11211"
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken auth_type password
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken project_domain_name Default
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken user_domain_name Default
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken project_name service
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken username glance
sudo crudini --set /etc/glance/glance-api.conf keystone_authtoken password GLANCE_PASS

# Lưu image local
sudo crudini --set /etc/glance/glance-api.conf glance_store stores "file,http"
sudo crudini --set /etc/glance/glance-api.conf glance_store default_store file
sudo crudini --set /etc/glance/glance-api.conf glance_store filesystem_store_datadir "/var/lib/glance/images/"

sudo crudini --set /etc/glance/glance-api.conf DEFAULT bind_host 10.20.13.56
```

```bash
openstack service create --name glance --description "OpenStack Image" image
openstack endpoint create --region RegionOne image public   http://10.20.13.56:9292
openstack endpoint create --region RegionOne image internal http://10.20.13.56:9292
openstack endpoint create --region RegionOne image admin    http://10.20.13.56:9292

sudo -u glance glance-manage db_sync
sudo systemctl enable --now glance-api
```

---

### D.2 Placement (inventory) — port 8778

```bash
sudo apt install -y placement-api
```


#### D.2 — `placement.conf`

```bash
sudo crudini --set /etc/placement/placement.conf placement_database connection "mysql+pymysql://placement:PLACEMENT_DBPASS@localhost/placement"
sudo crudini --set /etc/placement/placement.conf api auth_strategy keystone
sudo crudini --set /etc/placement/placement.conf keystone_authtoken auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/placement/placement.conf keystone_authtoken memcached_servers "localhost:11211"
sudo crudini --set /etc/placement/placement.conf keystone_authtoken auth_type password
sudo crudini --set /etc/placement/placement.conf keystone_authtoken project_domain_name Default
sudo crudini --set /etc/placement/placement.conf keystone_authtoken user_domain_name Default
sudo crudini --set /etc/placement/placement.conf keystone_authtoken project_name service
sudo crudini --set /etc/placement/placement.conf keystone_authtoken username placement
sudo crudini --set /etc/placement/placement.conf keystone_authtoken password PLACEMENT_PASS
```

```bash
openstack service create --name placement --description "Placement API" placement
openstack endpoint create --region RegionOne placement public   http://10.20.13.56:8778
openstack endpoint create --region RegionOne placement internal http://10.20.13.56:8778
openstack endpoint create --region RegionOne placement admin    http://10.20.13.56:8778

sudo placement-manage db sync
sudo systemctl restart apache2
```

---

### D.3 Nova (compute) — port 8774

```bash
sudo apt install -y nova-api nova-conductor nova-scheduler nova-novncproxy nova-compute
```


#### D.3 — `nova.conf` — các option quan trọng

```bash
# DB
sudo crudini --set /etc/nova/nova.conf database connection "mysql+pymysql://nova:NOVA_DBPASS@localhost/nova_api"
sudo crudini --set /etc/nova/nova.conf api_database connection "mysql+pymysql://nova:NOVA_DBPASS@localhost/nova_api"

# Rabbit + IP mgmt
sudo crudini --set /etc/nova/nova.conf DEFAULT transport_url "rabbit://openstack:RABBIT_PASS@localhost:5672/"
sudo crudini --set /etc/nova/nova.conf DEFAULT my_ip 10.20.13.56

# Placement client
sudo crudini --set /etc/nova/nova.conf placement auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/nova/nova.conf placement username placement
sudo crudini --set /etc/nova/nova.conf placement password PLACEMENT_PASS
sudo crudini --set /etc/nova/nova.conf placement project_name service

# Keystone (user nova) + Glance + VNC trên mgmt
sudo crudini --set /etc/nova/nova.conf keystone_authtoken auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/nova/nova.conf keystone_authtoken username nova
sudo crudini --set /etc/nova/nova.conf keystone_authtoken password NOVA_PASS
sudo crudini --set /etc/nova/nova.conf keystone_authtoken project_name service
sudo crudini --set /etc/nova/nova.conf glance api_servers "http://10.20.13.56:9292"
sudo crudini --set /etc/nova/nova.conf vnc server_listen 10.20.13.56
sudo crudini --set /etc/nova/nova.conf vnc server_proxyclient_address 10.20.13.56
```

| Option | Vai trò |
|--------|---------|
| `my_ip` | IP mgmt — metadata & RPC |
| `transport_url` | RabbitMQ |
| `placement/*` | Scheduler biết CPU/RAM còn bao nhiêu |
| `vnc/*` | Console VM qua mgmt |

```bash
openstack service create --name nova --description "OpenStack Compute" compute
openstack endpoint create --region RegionOne compute public   http://10.20.13.56:8774/v2.1
openstack endpoint create --region RegionOne compute internal http://10.20.13.56:8774/v2.1
openstack endpoint create --region RegionOne compute admin    http://10.20.13.56:8774/v2.1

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
sudo ln -sf /etc/neutron/plugins/ml2/ml2_conf.ini /etc/neutron/plugin.ini
```

### E.1 Cấu hình chính


#### E.1a — `neutron.conf`

```bash
sudo crudini --set /etc/neutron/neutron.conf database connection "mysql+pymysql://neutron:NEUTRON_DBPASS@localhost/neutron"
sudo crudini --set /etc/neutron/neutron.conf DEFAULT core_plugin ml2
sudo crudini --set /etc/neutron/neutron.conf DEFAULT transport_url "rabbit://openstack:RABBIT_PASS@localhost:5672/"
sudo crudini --set /etc/neutron/neutron.conf DEFAULT bind_host 10.20.13.56
sudo crudini --set /etc/neutron/neutron.conf DEFAULT auth_strategy keystone
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken memcached_servers "localhost:11211"
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken auth_type password
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken project_domain_name Default
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken user_domain_name Default
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken project_name service
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken username neutron
sudo crudini --set /etc/neutron/neutron.conf keystone_authtoken password NEUTRON_PASS
```

#### E.1b — `ml2_conf.ini` (ML2)

```bash
sudo crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 type_drivers "flat,vlan,vxlan"
sudo crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 tenant_network_types vxlan
sudo crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2 mechanism_drivers "openvswitch,l2population"
sudo crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2_type_flat flat_networks provider
sudo crudini --set /etc/neutron/plugins/ml2/ml2_conf.ini ml2_type_vxlan vni_ranges "1:1000"
```

| Tham số | Ý nghĩa |
|---------|---------|
| `tenant_network_types vxlan` | Mạng private overlay |
| `flat_networks provider` | Tên physical network cho provider |

#### E.1c — `openvswitch_agent.ini` + L3 + metadata

```bash
# OVS: provider → br-ex, tunnel endpoint = IP mgmt
sudo crudini --set /etc/neutron/plugins/ml2/openvswitch_agent.ini ovs bridge_mappings "provider:br-ex"
sudo crudini --set /etc/neutron/plugins/ml2/openvswitch_agent.ini ovs local_ip 10.20.13.56
sudo crudini --set /etc/neutron/plugins/ml2/openvswitch_agent.ini agent tunnel_types vxlan
sudo crudini --set /etc/neutron/l3_agent.ini DEFAULT interface_driver openvswitch
sudo crudini --set /etc/neutron/metadata_agent.ini DEFAULT nova_metadata_host 10.20.13.56
sudo crudini --set /etc/neutron/metadata_agent.ini DEFAULT metadata_proxy_shared_secret METADATA_SECRET
```

Trong `/etc/nova/nova.conf` (cùng `METADATA_SECRET`):

```bash
sudo crudini --set /etc/nova/nova.conf neutron url "http://10.20.13.56:9696"
sudo crudini --set /etc/nova/nova.conf neutron auth_url "http://10.20.13.56:5000/v3"
sudo crudini --set /etc/nova/nova.conf neutron auth_type password
sudo crudini --set /etc/nova/nova.conf neutron project_domain_name default
sudo crudini --set /etc/nova/nova.conf neutron user_domain_name default
sudo crudini --set /etc/nova/nova.conf neutron region_name RegionOne
sudo crudini --set /etc/nova/nova.conf neutron project_name service
sudo crudini --set /etc/nova/nova.conf neutron username nova
sudo crudini --set /etc/nova/nova.conf neutron password NOVA_PASS
sudo crudini --set /etc/nova/nova.conf neutron service_metadata_proxy true
sudo crudini --set /etc/nova/nova.conf neutron metadata_proxy_shared_secret METADATA_SECRET
```

### E.2 Bridge provider (`br-ex`)

Chỉ gắn **`eth0` (provider)** vào `br-ex`. **Không** đụng **`eth1` (mgmt)**.

> **Vì sao chạy xong “mất mạng”?**  
> Khi `eth0` vào bridge, IP và **default route** trên `eth0` thường **mất**. Nếu bạn SSH qua `eth0`, hoặc gateway mặc định nằm trên `eth0`, phiên sẽ rớt / máy không ra ngoài được.  
> **Luôn SSH qua mgmt `eth1` (`10.20.13.56`)** trước khi làm bước này.

**Bước 0 — Ghi lại cấu hình `eth0` (trên phiên SSH qua `eth1`):**

```bash
ip -4 addr show dev eth0
ip -4 route show
# Ví dụ lab: IP 10.3.54.179/22, gateway 10.3.52.1 — đổi đúng máy bạn
```

**Bước 1 — Tạo bridge và gắn `eth0`:**

```bash
sudo ovs-vsctl add-br br-ex
sudo ovs-vsctl add-port br-ex eth0
sudo ip link set eth0 up
sudo ip link set br-ex up
```

**Bước 2 — Chuyển IP provider từ `eth0` sang `br-ex` (bắt buộc nếu host cần ra mạng qua provider):**

```bash
sudo ip addr flush dev eth0
sudo ip addr add 10.3.54.179/22 dev br-ex
sudo ip link set br-ex up
sudo ip route replace default via 10.3.52.1 dev br-ex
```

Chỉ bỏ qua bước 2 nếu host **chỉ** dùng `eth1` để quản trị và không cần default route trên provider.

**Kiểm tra (vẫn ping được từ mgmt):**

```bash
ip -br a show eth1 eth0 br-ex
ip route
ping -c 2 10.20.13.56    # mgmt
ping -c 2 10.3.52.1      # gateway provider (đổi nếu lab khác)
```

**Khôi phục nếu làm sai / mất SSH (console hoặc còn cửa sổ `eth1`):**

```bash
sudo ip route del default dev br-ex 2>/dev/null || true
sudo ip addr flush dev br-ex
sudo ovs-vsctl del-port br-ex eth0
sudo ovs-vsctl del-br br-ex
sudo ip link set eth0 up
sudo ip addr add 10.3.54.179/22 dev eth0
sudo ip route replace default via 10.3.52.1 dev eth0   # đổi gateway đúng lab
```

```text
VM ── vxlan ── br-int ── router ── br-ex ── eth0 ── LAN provider
API / CLI ───────────────────── eth1 (mgmt) ────────────────────
```

### E.3 Đăng ký & khởi động

```bash
openstack service create --name neutron --description "OpenStack Networking" network
openstack endpoint create --region RegionOne network public   http://10.20.13.56:9696
openstack endpoint create --region RegionOne network internal http://10.20.13.56:9696
openstack endpoint create --region RegionOne network admin    http://10.20.13.56:9696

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
sudo sed -i "s/^OPENSTACK_HOST.*/OPENSTACK_HOST = \"10.20.13.56\"/" \
  /etc/openstack-dashboard/local_settings.py
sudo sed -i "s|^OPENSTACK_KEYSTONE_URL.*|OPENSTACK_KEYSTONE_URL = \"http://10.20.13.56:5000/v3\"|" \
  /etc/openstack-dashboard/local_settings.py

sudo systemctl reload apache2
# Trình duyệt: http://10.20.13.56/horizon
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
openstack network create --share --external \
  --provider-physical-network provider \
  --provider-network-type flat provider-net

openstack subnet create --network provider-net \
  --subnet-range 10.3.52.0/22 \
  --gateway 10.3.52.1 \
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

> Điều chỉnh `--allocation-pool` và `--gateway` cho khớp DHCP/router thật. API OpenStack và CLI vẫn dùng **`10.20.13.56`**.

---

## G. Xử lý sự cố

| Triệu chứng | Kiểm tra |
|-------------|----------|
| `token issue` 401 | `OS_*`, `chrony`, `ADMIN_PASS` |
| `nova-compute` down | `journalctl -u nova-compute`, `kvm-ok` |
| VM không IP | Subnet có `--dhcp`; metadata agent **up**; `METADATA_SECRET` khớp |
| Không ping floating IP | `ovs-vsctl show` · `br-ex` có `eth0` · security group |
| Mất mạng sau `br-ex` | SSH qua `eth1`; chuyển IP + default route sang `br-ex` (mục E.2) |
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

- `auth_url` = `http://10.20.13.56:5000/v3`  
- `project_name` = `service`  
- `username` / `password` = user dịch vụ tương ứng  
- `memcached_servers` = `localhost:11211`  

---

*Tài liệu lab — OpenStack Yoga, Ubuntu 22.04. IP host qua DHCP (`10.20.13.56`); VM trên provider qua Neutron DHCP. Đổi tên NIC, pool, gateway và mật khẩu theo môi trường thật.*
