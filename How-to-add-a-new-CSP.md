* 작업 순서
 1. 추가할 csp에 계정 생성 및 필요한 credential 생성
    * [https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config](https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config) 참고

 2. 사용할 region 이나 spec 정보 확인
    * [https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env) 참고

 3. 추가해야할 파일 목록 (위에서 확인한 정보를 바탕으로 아래 파일에 추가함 아래는 최근 추가한 NHNCLOUD 기준임)
    * docs/test -> conf.env
      - driver 등록 <br/>
    <pre><code>export c_NHNCLOUD_DRIVER="nhncloud-driver-v1.0"</pre></code>
    * docs/test -> batch-register-cloud-info.sh
      - credential 정보 기입 <br/>
     <pre><code> # NHN Cloud
     export NHN_IDENTITY_ENDPOINT="https://api-identity.infrastructure.cloud.toast.com"
     export NHN_USERNAME="XXX@XXXXX.XXX"
     export NHN_PASSWORD="XXXXXX" 
     export NHN_TENANT_ID="xxxxxxxxxxxxxxxxxxxxxx"
     export NHN_DOMAINNAME="default"
     export NHN_REGION="KR1"
     export NHN_ZONE="kr-pub-a"

     ./connectioninfo-create.sh NHNCLOUD </code></pre>
    * docs/test -> connectioninfo-create.sh
      - credential 정보를 등록하는 스크립트 추가
    * src/core/app -> const.go
      - csp 항목에 추가
    * src/core/model -> types.go
      - Node struct 에 csp 추가
    * src/core/service -> csp.go
      - image spec 등록. 리전별로 image가 다르면 image map 생성
      - cidr 대역대 할당
    * src/core/service -> mcir.go
      - csp validate 부분에 csp 추가
