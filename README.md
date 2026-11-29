# 🛡️ Operation: Section-9-Override (Woven-Cloud & V2X Telemetry Purple Team Lab)
# 🛡️ オペレーション：セクション9・オーバーライド（Wovenクラウド＆V2Xテレメトリ パープルチーム演習）

## 📌 Executive Summary / 概要
**English:**  
An end-to-end Red/Purple Team simulation modeled after next-generation connected mobility and smart-city cloud infrastructure (Woven/Arene & V2X MQTT architecture). This engagement demonstrates initial access via API command injection, Kubernetes (`k3s`) ServiceAccount token exfiltration, RBAC privilege escalation, host node escape, and defensive remediation using least-privilege RBAC and SOC log auditing.

**日本語:**  
次世代コネクテッドモビリティおよびスマートシティのクラウド基盤（Woven/AreneおよびV2X MQTTアーキテクチャ）をモデルにした、エンドツーエンドのレッド/パープルチーム演習です。APIコマンドインジェクションによる初期侵入から、Kubernetes（`k3s`）ServiceAccountトークンの窃取、RBAC権限昇格、ホストノード脱出、そして最小権限の原則（PoLP）とSOCログ監査による防御・修復までを網羅しています。

---

## 🏗️ Lab Architecture / ラボ構成
* **Attack Node (攻撃ノード):** Parrot Security OS / WSL2 (`kubectl`, `curl`, `jq`, `nmap`)
* **Target Infrastructure (ターゲット基盤):** Rocky Linux (`woven-target-node.lan` / `192.168.1.168`) running `k3s`
* **Target Services (対象サービス):**
  * `Serano-Fintech-Gateway` (NodePort `30888` — Vulnerable diagnostic endpoint)
  * `k3s API Server` (Port `6443` — Overprivileged `laughingman-sa` ClusterRoleBinding)
  * `V2X MQTT Telemetry & Digital Twin Secrets` (`kube-system` & `woven-core-identity`)

---

## ⚔️ Attack & Remediation Phases / 攻撃および修復フェーズ

### Phase 1 & 2: Reconnaissance & Initial Access / 偵察および初期侵入
* **Finding:** Enumerated NodePort `30888` and identified OS command injection in `/api/v1/health?host=127.0.0.1`.
* **Action:** Executed remote commands as `root` inside the container and extracted the mounted Kubernetes ServiceAccount JWT token (`/var/run/secrets/kubernetes.io/serviceaccount/token`).

### Phase 3: Privilege Escalation & Cluster Takeover / 権限昇格およびクラスター掌握
* **Finding:** `kubectl auth can-i --list` revealed `laughingman-debug-binding` granted cluster-wide `[get, list, create, exec]` permissions on `pods`, `secrets`, and `nodes`.
* **Action:**
  * Harvested sensitive cluster secrets (`woven-arene-api-keys`, `digital-twin-master-key`, `mosquitto-auth`).
  * Deployed a privileged Alpine container mounting the host root filesystem (`hostPath: /`) and executed `chroot /host id` (`uid=0(root)`), proving full underlying Rocky Linux node compromise.

### Phase 4: Aramaki-SOC Audit & Purple Team Hardening / SOC監査およびパープルチーム堅牢化
* **Detection:** Audited cluster events (`kubectl get events -A`) and system logs (`/var/log/secure`) to identify unauthorized pod deployments (`section9-escape`).
* **Eradication & Remediation:**
  * Terminated all rogue privileged pods across `default` and `serano-cloud` namespaces.
  * Deleted the overly permissive `ClusterRoleBinding` (`laughingman-debug-binding`).
  * Enforced a namespace-scoped `Role` and `RoleBinding` (`serano-readonly-role`) restricting `laughingman-sa` strictly to `get` and `list` on `pods` within `serano-cloud`.

---

## 🎯 Skills & Frameworks Mapped / 対応スキル・フレームワーク
* **Offensive Security:** API Command Injection, JWT Extraction, Kubernetes RBAC Enumeration, Privileged Container Host Escape
* **Defensive & Compliance:** Least-Privilege RBAC Hardening, Event/Audit Log Forensics, **ISMAP** & **CompTIA PenTest+ (PT0-003)** Alignment
# 🛡️ Operation: Section-9-Override (Woven-Cloud & V2X Telemetry Purple Team Lab)
# 🛡️ オペレーション：セクション9・オーバーライド（Wovenクラウド＆V2Xテレメトリ パープルチーム演習）

## 📌 Executive Summary / 概要
**English:**  
An end-to-end Red/Purple Team simulation modeled after next-generation connected mobility and smart-city cloud infrastructure (Woven/Arene & V2X MQTT architecture). This engagement demonstrates initial access via API command injection, Kubernetes (`k3s`) ServiceAccount token exfiltration, RBAC privilege escalation, host node escape, and defensive remediation using least-privilege RBAC and SOC log auditing.

**日本語:**  
次世代コネクテッドモビリティおよびスマートシティのクラウド基盤（Woven/AreneおよびV2X MQTTアーキテクチャ）をモデルにした、エンドツーエンドのレッド/パープルチーム演習です。APIコマンドインジェクションによる初期侵入から、Kubernetes（`k3s`）ServiceAccountトークンの窃取、RBAC権限昇格、ホストノード脱出、そして最小権限の原則（PoLP）とSOCログ監査による防御・修復までを網羅しています。

---

## 🏗️ Lab Architecture / ラボ構成
* **Attack Node (攻撃ノード):** Parrot Security OS / WSL2 (`kubectl`, `curl`, `jq`, `nmap`)
* **Target Infrastructure (ターゲット基盤):** Rocky Linux (`woven-target-node.lan` / `192.168.1.168`) running `k3s`
* **Target Services (対象サービス):**
  * `Serano-Fintech-Gateway` (NodePort `30888` — Vulnerable diagnostic endpoint)
  * `k3s API Server` (Port `6443` — Overprivileged `laughingman-sa` ClusterRoleBinding)
  * `V2X MQTT Telemetry & Digital Twin Secrets` (`kube-system` & `woven-core-identity`)

---

## ⚔️ Attack & Remediation Phases / 攻撃および修復フェーズ

### Phase 1 & 2: Reconnaissance & Initial Access / 偵察および初期侵入
* **Finding:** Enumerated NodePort `30888` and identified OS command injection in `/api/v1/health?host=127.0.0.1`.
* **Action:** Executed remote commands as `root` inside the container and extracted the mounted Kubernetes ServiceAccount JWT token (`/var/run/secrets/kubernetes.io/serviceaccount/token`).

### Phase 3: Privilege Escalation & Cluster Takeover / 権限昇格およびクラスター掌握
* **Finding:** `kubectl auth can-i --list` revealed `laughingman-debug-binding` granted cluster-wide `[get, list, create, exec]` permissions on `pods`, `secrets`, and `nodes`.
* **Action:**
  * Harvested sensitive cluster secrets (`woven-arene-api-keys`, `digital-twin-master-key`, `mosquitto-auth`).
  * Deployed a privileged Alpine container mounting the host root filesystem (`hostPath: /`) and executed `chroot /host id` (`uid=0(root)`), proving full underlying Rocky Linux node compromise.

### Phase 4: Aramaki-SOC Audit & Purple Team Hardening / SOC監査およびパープルチーム堅牢化
* **Detection:** Audited cluster events (`kubectl get events -A`) and system logs (`/var/log/secure`) to identify unauthorized pod deployments (`section9-escape`).
* **Eradication & Remediation:**
  * Terminated all rogue privileged pods across `default` and `serano-cloud` namespaces.
  * Deleted the overly permissive `ClusterRoleBinding` (`laughingman-debug-binding`).
  * Enforced a namespace-scoped `Role` and `RoleBinding` (`serano-readonly-role`) restricting `laughingman-sa` strictly to `get` and `list` on `pods` within `serano-cloud`.

---

## 🎯 Skills & Frameworks Mapped / 対応スキル・フレームワーク
* **Offensive Security:** API Command Injection, JWT Extraction, Kubernetes RBAC Enumeration, Privileged Container Host Escape
* **Defensive & Compliance:** Least-Privilege RBAC Hardening, Event/Audit Log Forensics, **ISMAP** & **CompTIA PenTest+ (PT0-003)** Alignment
