
### elasticsearch 모듈 설치 

<pre>
npm install --save elasticsearch
</pre>


### 세팅방법
<pre>
import elasticsearch from 'elasticsearch';
/*
host의 id:pass는 shield를 사용할 시에 사용자인증을 위해 작성하였다.
*/
const elasticClient = new elasticsearch.Client({
    host: 'id:pass@localhost:9200/',
    log: 'debug'
});
</pre>


### API 사용시 주의사항
* index 명과 type명은 소문자로 작성하여야 한다.

* create와 index함수는 다음과 같은 차이가 있다.
> create : putifabsent 방식, id가 없을 경우 오류, 중복일 경우도 오류<br>
> index : 중복일 경우 덮어쓴다. id가 없을 경우 자동생성