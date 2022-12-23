- #### [Target Spider] https://github.com/cloud-barista/cb-spider/releases/tag/v0.7.0

- #### [Target Tumblebug] https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.7.0

- #### [Target MCKS] https://github.com/cloud-barista/cb-mcks/releases/tag/v0.7.1

- #### [Target CSP] AWS, Azure, GCP, IBM, OpenStack, NCP VPC, NCP Classic, NHN Cloud 
  - ##### alibaba - CreateVm 시 retrun 값이  "message":"no result" 로 vm생성실패로 인해 제외.
- #### [Target Resources] Cluster create/delete, Node add/remove

- #### [Test Tools] Test Scripts (REST API)
  - ##### https://github.com/cloud-barista/cb-mcks/wiki/How-to-use-REST-API

- #### [Test Case] 
       default : CP count 1 - Worker count 1
       etcd external : CP count 3 - Worker count 1 

- #### [Test period] Nov.21.2022 ~ Dec.7.2022

- #### [Test Results] 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;Worker<br>CP &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; | AWS | Azure | GCP | IBM | OpenStack | NCP VPC | NCP Classic | NHN Cloud
-- | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: 
AWS| O | O | O | O | X | O | O | O
Azure | O | O | O | O | X | O | O | O
GCP | O | O | O | O | X | O | O | O
IBM | O | O | O | O | X | O | O | O
OpenStack  | X | X | X | X | O | X | X | X
NCP VPC | O | O | O | O | X | O | O | O
NCP Classic | O | O | O | O | X | O | O | O
NHN Cloud | O | O | O | O | X | O | O | O


<br>
<br>

#### [CSP Region/Spec Info]


| | AWS | Azure | GCP | IBM | OpenStack | NCP VPC | NCP Classic | NHN Cloud
|-- | -- | -- | -- | -- | -- | -- | -- | --
|Region/Zone | config-aws-ap-northeast-3 | config-azure-koreacentral | config-gcp-asia-northeast3 | config-ibm-jp-osa | config-openstack-regionone | config-ncpvpc-sgn | -config-ncp-kr | config-nhncloud-kr2 
|VM Spec | t3.medium | Standard_B2s | e2-standard-2 | bx2-2x8 | m1.large | SVR.VSVR.HICPU.C004.<br>M008.NET.SSD.B050.G002 | SPSVRSTAND000004 | m2.c4m8
