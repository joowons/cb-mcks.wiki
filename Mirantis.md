# Mirantis 제품 조사

## MKE (Mirantis Container Cloud)

MKE는 관리 webUI(Universal Control Plane – UCP), Calico 컨테이너 네트워킹 및 Istio 인그레스를 갖춘 완전한 기능을 갖춘 엔터프라이즈 Kubernetes 라고 소개하고 있다.   
Content Trust 및 FIPS 140-2 암호화가 내장되어 있고 DISA STIG 인증을 받았고 작업자에 대해 Kubernetes, Swarm 또는 혼합 오케스트레이션을 제공한다.  
Mirantis Launchpad를 사용해서 클러스터를 설치, 배포, 수정 및 업데이트할 수 있다.

- MKE노드의 최소 하드웨어 사양 
  - 관리자 8GB RAM
  - 작업자 4GB RAM
  - vCPU 2개
  - 최소 40GB 디스크 공간

- 사용법 ([DOC](https://www.mirantis.com/download/mirantis-cloud-native-platform/mirantis-kubernetes-engine/))
  - Launchpad Deployer 다운로드 후 아래와 같이 실행
  
  ```
  $ sudo chmod +x launchpad    
  $ ./launchpad version                //버전확인
  $ ./launchpad register               //Launchpad 등록
  $ ./launchpad init > launchpad.yaml  //클러스터 설정 yaml 작성
  $ vi launchpad.yaml
  -------------------------------------------
  apiVersion: launchpad.mirantis.com/mke/v1.3
  kind: mke
  metadata:
    name: my-mke-cluster
  spec:
    hosts:
    - ssh:
        address: 125.6.45.124     
        user: ubuntu
        port: 22
        keyPath: ./mke-ssh.pem
      role: manager
    - ssh:
        address: 125.6.45.141
        user: ubuntu
        port: 22
        keyPath: ./mke-ssh.pem
      role: worker
    mke:
      version: 3.6.0
      installFlags:
        - --admin-username=admin
        - --admin-password=jina1234
        - --pod-cidr="10.0.0.0/16"
    mcr:
      version: 20.10.13
    cluster:
      prune: false
  -------------------------------------------
  $ ./launchpad apply
  ```
  - 실행 결과
  ![](/Users/leejoowon/스크린샷 2023-01-12 14.21.44.png)
  

## k0s (Kubernetes Distribution)

k0s는 Raspberry Pis 에서도 실행되는 가벼운 Kubernetes 배포판이다. 
Kubernetes 배포 설치 및 실행의 복잡성을 크게 줄여 새 클러스터를 몇 분 안에 부트스트랩할 수 있다.

- k0s를 이용한 단일노드 구성의 빠른 설치 
  - vm 에서 직접 실행
  ```
  $ curl -sSLf https://get.k0s.sh | sudo sh  //스크립트 다운로드
  $ sudo k0s install controller --single     //단일 노드 k0s를 설치
  $ sudo k0s start                           //k0s 서비스 시작
  $ sudo k0s status                          //K0s 상태 확인
  $ sudo k0s kubectl get nodes               //node 확인 가능
  ```
- k0sctl 명령줄을 통한 멀티노드 설치
  - SSH를 사용. 제공된 호스트 정보를 토대로 호스트를 구성하고 k0s를 배포한 다음 k0s 노드를 연결하여 클러스터를 구성함.
  - 자동 업그레이드를 위해서는 k0sctl 로 설치 필요.
  
  1. k0sctl 도구 설치 [k0sctl github](https://github.com/k0sproject/k0sctl#installation)
  ```
  $ k0sctl init > k0sctl.yaml
  $ vi k0sctl.yaml
  -------------------------------------------
  apiVersion: k0sctl.k0sproject.io/v1beta1
  kind: Cluster
  metadata:
    name: k0s-cluster
  spec:
    hosts:
    - ssh:
        address: 125.6.45.83
        user: ubuntu
        port: 22
        keyPath: ./k0s.pem
      role: controller
    - ssh:
        address: 125.6.44.22
        user: ubuntu
        port: 22
        keyPath: ./k0s.pem
      role: worker
    k0s:
      version: 1.25.4+k0s.0
      dynamicConfig: false
  -------------------------------------------
  $ k0sctl apply --config k0sctl.yaml
  ```
  - 사용법 ([DOC](https://docs.k0sproject.io/v1.25.4+k0s.0/))
  - 사용법 ([DOC](https://docs.k8slens.dev/))
## Lens (Kubernetes IDE)