### 기본 사항

1. npm 모듈 설치
```
npm installl
```
2. sequelize-cli 초기화
  - 현재 프로젝트내에 이미 진행되었으므로 생략
```
npx sequelize-cli init
```
3. 마이그레이션 수행
```
npx sequelize-cli db:migrate;
```
4. 마이그레이션 롤백(메타테이블 관련내용)
```
npx sequelize-cli db:migrate:undo;
```

### 마이그레이션 관련 내용
1. 마이그레이션 구조
- config 설정과 관련된 내용은 config/config.json에 기재되어 있음
- 불러올 모델과 관련된 내용은 models에 파일 생성 후 index.js에 모델 불러오는 코드 기입
![모델 불러오기](https://github.com/jo-narae/images/blob/master/20190711095749.png)
- 마이그레이션 수행할 코드는 migrations에 js파일로 등록
![구조 이미지](https://github.com/jo-narae/images/blob/master/20190711095039.png)

1-1. 마이그레이션 파일명 규칙
- 마이그레이션 실행 후 메타 테이블에서 어디까지 수행되었는지 관리하므로 파일명 규칙에 유의해야 함
- 파일명은 YYYYMMDD_테이블명.js로 생성한다.

2. 모델 작성
![모델 작성법](https://github.com/jo-narae/images/blob/master/20190711095153.png)

3. 마이그레이션 코드 작성
![alter 문 예제](https://github.com/jo-narae/images/blob/master/20190711095200.png)

### 메타테이블 관련
![메타테이블](https://github.com/jo-narae/images/blob/master/20190711140527.png)
- 마이그레이션 수행 후 자동으로 메타테이블이 생성됨(SequelizeMeta)
- 메타테이블에 name 컬럼에 현재까지 마이그레이션한 파일명들이 기록됨
- **마이그레이션을 일부만 재수행하고 싶을 경우에 마이그레이션 롤백을 하는 것보다 이 테이블에서 row를 삭제하고 해주는 것이 좋음**
- **롤백 명령문의 경우 메타테이블의 데이터를 싹 날리기 때문에 처음부터 다시 마이그레이션을 해야 하는 경우 발생함**
- 만약 마이그레이션 후 필요 없는 파일이 있다면 migrations 폴더에서 삭제하는 것을 권장함