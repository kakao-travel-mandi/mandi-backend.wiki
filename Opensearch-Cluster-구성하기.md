# Goal

1. Opensearch 클러스터 구성 방법 소개
2. Opensearch Dashboard 구성 방법 소개

# TO-DO

* [x] Opensearch 설치 및 구성 방법 소개
* [x] Opensearch 클러스터 구성 방법 소개
* [ ] Opensearch dashboard 설치 및 구성 방법 소개
* [ ] Opensearch 클러스터 운영 방안

# OpenSearch 란?

> Elasticsearch에서 파생된 오픈 소스 검색 및 분석 엔진

- AWS에서 Elasticsearch를 OpenSearch라는 이름의 오픈소스 서비스로 재탄생한 버전의 제품으로, Apache License 2.0 라이선스를 사용하기 때문에 기업에서 무료로 사용할 수 있다.
- Elasticsearch와 같이 어플리케이션 모니터링, 로그 분석 및 시각화 등에 자주 사용된다.
- 자체 관리형 또는 AWS 완전 관리형 서비스로 이용할 수 있다.

![image](https://github.com/user-attachments/assets/27acfeff-f6f1-4316-a1cf-5708bb45d1c6)

## OpenSearch vs. Amazon OpenSearch Service

Amazon OpenSearch Service는 AWS가 제공하는 OpenSearch에 대한 완전관리형 서비스이다.
OpenSearch 클러스터 운영에 대한 심층적인 전문성을 쌓을 필요 없이 클러스터를 실행하고 확장할 수 있다.
AWS 중심의 인프라를 사용한다면 Amazon OpenSearch Service의 도입을 고려해보는 것도 좋다.

![image](https://github.com/user-attachments/assets/78af2cc0-d578-4645-948d-283ce35f458f)

## 라이선스
Elasticsearch의 경우 7.11 버전부터 라이선스가 변경되어 이후 버전은 유료 혹은 사용 범위가 제한된다.
반면 OpenSearch는 상업적 이용을 허용하는 라이선스(Apache License 2.0)를 사용하기 때문에 Elasticsearch 대한 대안책으로 사용될 수 있다.

# Opensearch cluster 설치 및 구성

클러스터 구성을 위하여 4개의 VM을 준비한다.

![image](https://github.com/user-attachments/assets/ee20e678-2c5d-4efe-96f1-8399cf7f83c5)

| Role | Description |
| ---- | ----------- |
| Cluster Manager | 클러스터의 전반적인 운영을 관리하고 클러스터 상태를 추적합니다. 여기에는 인덱스 생성 및 삭제, 클러스터에 가입하고 탈퇴하는 노드 추적, 클러스터의 각 노드 상태 확인(ping 요청 실행), 노드에 샤드 할당이 포함됩니다. |
| Coordinating | 클라이언트 요청을 데이터 노드의 샤드에 위임하고, 결과를 수집하여 하나의 최종 결과로 집계한 후, 이 결과를 클라이언트로 다시 전송합니다. |
| Data | 데이터를 저장하고 검색합니다. 로컬 샤드에서 모든 데이터 관련 작업(인덱싱, 검색, 집계)을 수행합니다. |


## 구성 환경

* Ubuntu Server 22.04 LTS (16GB)

| No. | hostname | IP | node roles |
| --- | -------- | --- | ---------- |
| #1 | os-1 | <span style="color:rgb(51, 51, 51);">198.18.0.20</span> | cluster manager |
| #2 | os-2 | <span style="color:rgb(51, 51, 51);">198.18.0.13</span> | coordinating |
| #3 | os-3 | <span style="color:rgb(51, 51, 51);">198.18.0.34</span> | data |
| #4 | os-4 | <span style="color:rgb(51, 51, 51);">198.18.0.24</span> | data |

## 네트워크 구성

opensearch 서버를 구성하기 위해 필요한 port 정보는 다음과 같다.

| 포트번호 | 설명 |
| ---- | --- |
| 5601 | OpenSearch Dashboards |
| 9200 | OpenSearch REST API |
| 9300 | Node communication and transport (internal), cross cluster search |
| 9600 | Performance Analyzer |

다음과 같이 보안그룹에서 위에 명시된 포트번호를 인바운드 규칙에 추가한다.

## 클러스터 노드 실행 환경 구성

클러스터 구성을 위해 4대의 인스턴스 모두 Opensearch를 설치해야 한다.

### 1\. JDK 설치

Opensearch 실행을 위해 JDK가 설치되어 있어야 한다. 각 버전에 따라 호환되는 JDK 버전을 참고하여 설치를 진행한다.

| OpenSearch Version | Compatible Java Versions | Bundled Java Version |
| ------------------ | ------------------------ | -------------------- |
| 1.0–1.2.x | 11, 15 | 15.0.1+9 |
| 1.3.x | 8, 11, 14 | 11.0.24+8 |
| 2.0.0–2.11.x | 11, 17 | 17.0.2+8 |
| 2.12.0+ | 11, 17, 21 | 21.0.4+7 |

Opensearch 최신 버전 (2.17.1) 설치를 위해 JDK 21 버전을 설치:

```shell
sudo apt update && sudo apt install openjdk-21-jre-headless -y
```

### 2\. vm\.max\_map\_count

Opensearch를 프로덕션 환경에서 수행하기 위해서는 반드시 `vm.max_map_count` 설정 값이 적어도 262144 이상으로 설정되어 있어야 한다.

```shell
cat /proc/sys/vm/max_map_count
```

만약 현재 값이 65530로 설정되어 있다면, 다음 명령어를 수행하여 262144로 값을 변경한다.

```shell
sudo echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```

![image](https://github.com/user-attachments/assets/5b1bde98-8bed-4747-9e6b-4dbe6e43afe0)

### 3\. 패키지 다운로드 및 설치

Opensearch에서 제공하는 Debian 기반 패키지 파일을 다운로드 받는다.

```shell
wget https://artifacts.opensearch.org/releases/bundle/opensearch/2.17.1/opensearch-2.17.1-linux-x64.deb
```

Opensearch 2.12 버전 이상부터는 기본적으로 제공되는 데모 보안 구성을 위해 비밀번호를 설정해야 한다.

> For new installations of OpenSearch 2.12 and later, you must define a custom admin password in order to set up a demo security configuration.
>
> 출처 - [Opensearch Docs - install opensearch/Debian](https://opensearch.org/docs/latest/install-and-configure/install-opensearch/debian/)

이때 비밀번호는 다음 규칙을 준수해야 정상적으로 설정할 수 있다.

* Minimum 8 characters
* Must contain at least one uppercase letter [A–Z]
* One lowercase letter [a–z]
* One digit [0–9]
* One special character

다음 명령어를 수행하여 비밀번호를 설정하고 패키지를 설치한다.

```shell
sudo env OPENSEARCH_INITIAL_ADMIN_PASSWORD=<custom-admin-password> dpkg -i opensearch-2.17.1-linux-x64.deb
```


### 4\. 추가 환경 구성

공식문서에서는 Opensearch를 실제 운영환경으로 설정하기 위해 몇 가지 환경 설정을 추가할 것을 권장하고 있다.
권장되는 설정 목록은 다음과 같다:

* OpenSearch를 호스트의 IP 또는 네트워크 인터페이스 연결
* 초기 및 최대 JVM 힙 크기 설정
* JDK 환경 변수 정의
* TLS 인증서 구성
* 사용자 지정 비밀번호를 사용하여 관리자 계정 생성

#### **JVM heap 크기 설정**

초기 및 최대 힙 크기에 대한 값을 수정한다. 공식 문서에서는 이 값을 사용 가능한 시스템 메모리의 절반으로 설정하는 것을 권장한다.

> As a starting point, you should set these values to half of the available system memory. For dedicated hosts this value can be increased based on your workflow requirements. As an example, if the host machine has 8 GB of memory, then you might want to set the initial and maximum heap sizes to 4GB.

인스턴스 선택 시 메모리를 16GB로 구성했으므로, 힙 크기를 8GB로 설정하였다.

```shell
sudo vi /etc/opensearch/jvm.options
```

![image](https://github.com/user-attachments/assets/5aa6a311-44fd-470e-b689-ee0d441e3614)

이외의 추가 환경 구성은 각 클러스터 노드를 연결한 이후 진행한다.

# 클러스터 실행 환경 구성

각 노드 별로 JVM heap 크기까지 설정하면 클러스터를 구성할 수 있다.
각 클러스터 노드가 설치되어 있는 인스턴스에 접속하여 `/etc/opensearch` 이동한다.

## 1\. 구성 파일 수정

각 노드의 역할 별로 `opensearch.yml` 파일을 수정한다.

> Cluster Manager (os-1)

```yml
cluster.name: os-cluster
node.name: os-1
node.roles: [ cluster_manager ]
network.bind_host: 0.0.0.0
network.publish_host: 198.18.0.20
discovery.seed_hosts: ["198.18.0.20", "198.18.0.13", "198.18.0.34", "198.18.0.24"]
cluster.initial_cluster_manager_nodes: ["os-1"]
```

> Coordinating node (os-2)

```yml
cluster.name: os-cluster
node.name: os-2
node.roles: []
network.bind_host: 0.0.0.0
network.publish_host: 198.18.0.13 
discovery.seed_hosts: ["198.18.0.20", "198.18.0.13", "198.18.0.34", "198.18.0.24"]
cluster.initial_cluster_manager_nodes: ["os-1"]
```

> Data node 1 (os-3)

```yml
cluster.name: os-cluster
node.name: os-3
node.roles: [ data, ingest ]
network.bind_host: 0.0.0.0
network.publish_host: 198.18.0.34
discovery.seed_hosts: ["198.18.0.20", "198.18.0.13", "198.18.0.34", "198.18.0.24"]
cluster.initial_cluster_manager_nodes: ["os-1"]
```

> Data node 2 (os-4)

```yml
cluster.name: os-cluster
node.name: os-4
node.roles: [ data, ingest ]
network.bind_host: 0.0.0.0
network.publish_host: 198.18.0.24
discovery.seed_hosts: ["198.18.0.20", "198.18.0.13", "198.18.0.34", "198.18.0.24"]
cluster.initial_cluster_manager_nodes: ["os-1"]
```

## 2\. TLS 인증서 발급

Opensearch는 TLS 인증서를 사용하여 클라이언트가 호스트의 신원을 확인하고 클라이언트와 호스트 간의 트래픽을 암호화할 수 있도록 하여 클러스터에 대한 추가 보안을 제공한다.

Opensearch를 처음 설치하면 데모 TLS 인증서를 기본 설정으로 제공한다. 공식문서에서는 프로덕션 환경에서 Opensearch를 사용할 경우 이를 신뢰할 수 있는 인증서로 대체하여 안전한 통신을 보장하도록 만드는 것을 권장하고 있기 때문에, 데모 인증서를 대체하는 TLS 인증서를 발급받아 클러스터에 적용해보자.

> 공식 문서에서 제안하는 방식 중 하나인 자체 서명된 TLS 인증서를 발급받아 적용하는 방법을 사용하였다.
> 
> 참고: [Opensearch Docs - configure-tls](https://opensearch.org/docs/latest/install-and-configure/install-opensearch/debian/#configure-tls)

여기서 필요한 인증서 파일은 다음과 같다.

| 인증서 | 구분 |
| --- | --- |
| root-ca.pem | admin 인증서와 각 노드별 인증서를 발급받기 위해 필요한 루트 인증서, 각 노드에서 반드시 같은 루트 인증서를 가지고 있어야 한다. (각 노드에 대한 인증서 서명시 필요) |
| admin.pem | 관리자 권한으로 보안 작업을 수행할 수 있는 권한을 가진 클라이언트 인증서, Security Plugin 관련 구성을 변경하기 위해 필수로 가지고 있어야 한다. |
| nodeN.pem | 각 노드 별로 발급되는 인증서 (e.g. node1.pem, ..) 클러스터 내 노드 간, 클라이언트와 노드 간 통신을 보호하기 위해 사용된다. (선택 사항) |

위에서 필요한 인증서를 발급받기 위해 다음 스크립트 파일을 작성하여 수행한다.

```sh
#!/bin/sh

# Root CA
openssl genrsa -out root-ca-key.pem 2048
openssl req -new -x509 -sha256 -key root-ca-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=root.dns.a-record" -out root-ca.pem -days 730

# Admin cert
openssl genrsa -out admin-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in admin-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out admin-key.pem
openssl req -new -key admin-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=A" -out admin.csr
openssl x509 -req -in admin.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out admin.pem -days 730

# Node cert 1 (cluster manager node)
openssl genrsa -out node1-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node1-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node1-key.pem
openssl req -new -key node1-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=os-1.dns.a-record" -out node1.csr
echo 'subjectAltName=DNS:os-1.dns.a-record' > node1.ext
openssl x509 -req -in node1.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node1.pem -days 730 -extfile node1.ext

# Node cert 2 (coordinating node)
openssl genrsa -out node2-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node2-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node2-key.pem
openssl req -new -key node2-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=os-2.dns.a-record" -out node2.csr
echo 'subjectAltName=DNS:os-2.dns.a-record' > node2.ext
openssl x509 -req -in node2.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node2.pem -days 730 -extfile node2.ext

# Node cert 3 (data node 1)
openssl genrsa -out node3-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node3-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node3-key.pem
openssl req -new -key node3-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=os-3.dns.a-record" -out node3.csr
echo 'subjectAltName=DNS:os-3.dns.a-record' > node3.ext
openssl x509 -req -in node3.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node3.pem -days 730 -extfile node3.ext

# Node cert 4 (data node 2)
openssl genrsa -out node4-key-temp.pem 2048
openssl pkcs8 -inform PEM -outform PEM -in node4-key-temp.pem -topk8 -nocrypt -v1 PBE-SHA1-3DES -out node4-key.pem
openssl req -new -key node4-key.pem -subj "/C=CA/ST=ONTARIO/L=TORONTO/O=ORG/OU=UNIT/CN=os-4.dns.a-record" -out node4.csr
echo 'subjectAltName=DNS:os-4.dns.a-record' > node4.ext
openssl x509 -req -in node4.csr -CA root-ca.pem -CAkey root-ca-key.pem -CAcreateserial -sha256 -out node4.pem -days 730 -extfile node4.ext

# Cleanup
rm admin-key-temp.pem
rm admin.csr
rm node1-key-temp.pem
rm node1.csr
rm node1.ext
rm node2-key-temp.pem
rm node2.csr
rm node2.ext
rm node3-key-temp.pem
rm node3.csr
rm node3.ext
rm node4-key-temp.pem
rm node4.csr
rm node4.ext
```

위 스크립트 파일을 수행하면 다음과 같은 인증서가 생성되는 것을 확인할 수 있다.

![image](https://github.com/user-attachments/assets/6cd011e9-3fb7-4cef-a527-6a5b69cd773f)

위 화면에서는 cluster manager node에서 필요한 인증서를 모두 발급받았으며, 각 인증서를 필요한 인스턴스로 복사하여 사용한다.

| hostname | 인증서 |
| -------- | --- |
| os-1 | root-ca.pem, root-ca-key.pem, node1-key.pem, node1.pem |
| os-2 | root-ca.pem, root-ca-key.pem, node2-key.pem, node2.pem |
| os-2 | root-ca.pem, root-ca-key.pem, node3-key.pem, node3.pem |
| os-2 | root-ca.pem, root-ca-key.pem, node4-key.pem, node4.pem |

최종적으로는 다음과 같은 상태를 가지고 있어야 한다.

![image](https://github.com/user-attachments/assets/d2f9a010-4e8d-438a-9124-f706046cd89f)

이제 `opensearch.yml` 파일을 수정하여 발급받은 인증서에 대해 기입한다. (이때 demo로 설정된 `plugins.security` 부분은 모두 삭제하고 아래 내용을 기입한다.)

![image](https://github.com/user-attachments/assets/fd4e9d28-06a5-4ccb-858f-76c6072957e2)

### Opensearch cluster 테스트하기

Opensearch에서 제공하는 REST API를 통해 Opensearch가 정상적으로 설치되어 동작하는지 테스트할 수 있다.

```shell
curl -X GET https://localhost:9200 -u admin:<custom-admin-password> -k
```

API 호출 시 계정 정보를 같이 넘겨 주어야 한다. Opensearch 설치시 기본적으로 admin 계정 정보가 발급되며, 모든 API 요청은 계정 정보를 필요로 한다. (이때 ID는 기본 발급되는 admin 계정의 ID는 admin, 비밀번호는 패키지 설치 때 설정한 비밀번호이다.)

![](https://github.com/user-attachments/assets/d4ae57ae-9a66-4dbb-a655-4563cad1a372)

다음과 같이 클러스터 상태를 조회할 수 있다.

```shell
curl -X GET https://localhost:9200/_cluster/health?pretty -u admin:<custom-admin-password> -k
```

![](https://github.com/user-attachments/assets/e54c8ce4-7357-47bc-81d6-68f327f90eef)

위에서 설명한 보안 플러그인 외에 Opensearch 설치 시 기본적으로 제공되는 몇 가지 플러그인이 존재한다. 플러그인이 정상적으로 설치되었는지 조회하려면 아래 명령어를 수행한다.

```shell
curl -X GET https://localhost:9200/_cat/plugins?v -u admin:<custom-admin-password> -k
```

다음과 같이 각 노드에 설치된 플러그인을 조회할 수 있다.

![113](https://github.com/user-attachments/assets/9e151240-d6ec-4578-8cb3-50078c0e15b9)

# 참고

* [OpenSearch Docs - Creating a cluster](https://opensearch.org/docs/latest/tuning-your-cluster/)
