# 2015-08-24(월) notebook 타입 개발 환경

## 개요
- ipython에서 개발하는 환경
- 웹의 UI를 사용
- 실습하고, 결과를 html 파일로 저장.
- 이를 http://nbviewer.ipython.org/ 같은 사이트에 올려 공유 한다.
- 지인이 세미나 가서 실습한 예 : https://goo.gl/33ggNf (온라인으론 안보이네요. 다운로드해서 보세요)

# 2015-08-10(월) Spotify

# 2015-07-27(월) MSA(Micro Service Architecture)

# 2015-07-13(월)

# 2015-06-29(월) Docker

## 신규 참석자
- 최진영

## 자료
- 홈 : https://www.docker.com/
- 책 '가장 빨리 만나는 도커' : http://pyrasis.com/private/2014/11/30/publish-docker-for-the-really-impatient-book
- 동영상 Docker 실제 사용 보기
 - Docker로 RoR 배포하기 1/2 : https://www.youtube.com/watch?v=CC3E9UoCEZA
 - Docker로 RoR 배포하기 2/2 : https://www.youtube.com/watch?v=t_YzzLoyVn8

## 다음 주제
- java8의 JVM


# 2015-06-15(월) bitcoin

## General Data
- home: https://bitcoin.org/ko/

## 개요
- 중앙집중적이지 않은 가상화폐(블럭체인)
- 네트웍으로 검증

## 토의내용
- 중앙집중적이지 않은 구조이지만 실제로 사용이 확대된다면 거대한 중앙집단이 생길것이다.
- 블럭체인의 개념을 활용한 paas: https://www.ethereum.org/
- 검증하는 시간을 기다린다는 점이 사용성에서 떨어지지 않나 생각됨

## 다음 주제
- docker

# 2015-05-26(화) FlatBufferes

## General Data

- home : https://google.github.io/flatbuffers/index.html
- source home : https://github.com/google/flatbuffers

## 개요
- 시리얼라이징 방법 중 하나. 기존 방법 : protocolbuffers, avrio, thrift, json, xml
- schema 파일을 작성하고, 컴파일하여 java 등 언어의 소스코드를 자동생성.
- c#, c++, java, go, python 지원
- deserializing할 때 parsing이나 unpacking을 하지 않는다고 한다.
- 자체 데이타 메모리외에 별개의 메모리를 사용하지 않는다 한다.
- 모바일 게임을 타게팅했다고 한다.

## 소스내 주요 파일
- 스키마 파일 : [monster_test.fbs](https://github.com/google/flatbuffers/blob/master/tests/monster_test.fbs)
- 생성된 파일 : [Monster.java] (https://github.com/google/flatbuffers/blob/master/tests/MyGame/Example/Monster.java)
- 테스트 코드 : [JavaTest.java] (https://github.com/google/flatbuffers/blob/master/tests/JavaTest.java)

## 사용예
copy from https://github.com/google/flatbuffers/blob/master/tests/JavaTest.java

    // when read from binary data
    ByteBuffer bb = ByteBuffer.wrap(serializedBinaryData);
    Monster monster = Monster.getRootAsMonster(bb);
    short hp = monster.hp();
    Vec3 pos = monster.pos();
    
    // when write into binary data
    FlatBufferBuilder fbb = new FlatBufferBuilder();
   
    Monster.startMonster(fbb);
    Monster.addPos(fbb, Vec3.createVec3(fbb, 1.0f, 2.0f, 3.0f, 3.0,
                                                 Color.Green, (short)5, (byte)6));
    Monster.addHp(fbb, (short)80);
    Monster.addName(fbb, str);
    Monster.addInventory(fbb, inv);
    Monster.addTestType(fbb, (byte)Any.Monster);
    Monster.addTest(fbb, mon2);
    Monster.addTest4(fbb, test4);
    Monster.addTestarrayofstring(fbb, testArrayOfString);
    Monster.addTestbool(fbb, false);
    int mon = Monster.endMonster(fbb);

    Monster.finishMonsterBuffer(fbb, mon);

임도형 개인 의견
다
- write의 경우 사용이 살짝 번잡스럽다. 하지만 성능, 메모리 사용을 생각한다면 이정도는.

## Benchmark

같은 방식으로 구현된 Cap'n Proto가 있다
- home: https://capnproto.org
- source: https://github.com/sandstorm-io/capnproto
- 비교자료: https://capnproto.org/news/2014-06-17-capnproto-flatbuffers-sbe.html

## 토의

다음 주제는 bitcoin


# 2015-05-12(화) Splunk

## General Data

- splunk 홈 : http://ko.splunk.com/
- slideshare의 자료들 : http://www.slideshare.net/search/slideshow?searchfrom=header&q=splunk
- youtube의 자료들 : https://www.youtube.com/results?search_query=splunk

## 토의내용

- 설정없이 알아서 인식하고 분석하고 제안해주는 점이 오픈소스와 확연히 구분되는 부분이다.
- Mesos + Marathon + Chronos + Docker 를 사용하여 전체 환경 구성과 운영을 어떤식으로 해볼지 고민 가치가 있다. [#3](../issues/3)
   - 설정 시 가상화서비스 위에 가상화를 하다보니 이슈가 조금 있어서 애먹음
   - 로드밸런싱은 전체 Mesos 슬레이브를 거는 방식도 고려

# 2015-04-27(월) RDD, Spark

## 자료들

- 하용호씨의 RDD 설명 : http://www.slideshare.net/yongho/rdd-paper-review
- 호용호씨 slide에서 언급된 2 논문
  * http://www.cs.berkeley.edu/~matei/papers/2010/hotcloud_spark.pdf
  * https://www.cs.berkeley.edu/~matei/papers/2012/nsdi_spark.pdf
- 관련 책 : https://www.safaribooksonline.com/library/view/learning-spark/9781449359034/

## 방식 논의

- 다음 주제는 splunk
- 공유 문서를 만들자.
- 제안하는 주제를 리스트에 올리고, 이를 투표해서 다음 주제를 정하자.
- 지식 전달이 아닌, 생각들을 공유하고 토의하자. 그럴려면 공부하고 와야 한다.
- 2주에 한번 씩 진행. 술자리에서 더 취하기 전 30분에 집중적으로.