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
