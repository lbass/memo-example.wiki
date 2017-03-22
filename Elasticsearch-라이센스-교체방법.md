
comic-collector에서 사용하는 Elasticsearch는 Trial라이센스를 제공하는데 필요할 경우<br>
부분기능만 지원하는 프리라이센스 사용이 가능하다.

[라이센스확인페이지](https://www.elastic.co/subscriptions)

페이지에서 Free License 를 클릭하면 개인정보 입력 후 이메일로 라이센스 다운로드 페이지로 이동이 가능하다.<br>
변경방법에 대한 페이지 링크도 제공하는데 다음과 같다.

<pre>
curl -XPUT 'http://<host>:<port>/_license' -d @license.json
</pre>

Elasticsearch의 head를 설치하였다면 Any Request탭에서도 가능하다.<br>
(PC에 curl 설정이 잘 안되서...)

입력 값은 아래와 같다.
<pre>
method : Put
url : http://localhost:9200/_license
data : json의 데이터
</pre>
_* json 라이센스 파일의 데이터를 복사하여 붙여 넣으면 된다._

Get으로 http://localhost:9200/_license/ 로 결과 확인