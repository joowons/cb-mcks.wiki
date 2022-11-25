* 작업 순서
  1. 추가할 csp에 계정 생성 및 필요한 credential 생성
   * <a href="https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config" target="_blank"> https://github.com/cloud-barista/cb-spider/tree/master/api-runtime/rest-runtime/test/connect-config </a>
  2. 사용할 region 이나 spec 정보 확인
   * [https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/conf.env){:target="_blank"} 참고


* 추가해야할 항목
  * docs/test -> batch-register-cloud-info.sh <br/>
    - 추가할 csp의 credential 정보 기입
  * docs/test -> connectioninfo-create.sh <br/>
    - credential 정보를 등록하는 스크립트 추가
  * src/core/app -> const.go <br/>
    - csp 항목에 추가
  * src/core/model -> types.go <br/>
    - Node struct 에 csp 추가
  * src/core/service -> csp.go <br/>
    - image spec 등록. 리전별로 image가 다르면 image map 생성 <br/>
    - cidr 대역대 할당
  * src/core/service -> mcir.go <br/>
    - csp validate 부분에 csp 추가 <br/>
