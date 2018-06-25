ZooKeeper?

분산 서버 환경을 위한 서비스 코디네이트 시스템

공식페이지
http://zookeeper.apache.org/
https://zookeeper.apache.org/doc/r3.1.2/zookeeperStarted.html

homebrew로 설치

설정 파일 구성
tickTime=2000
dataDir=/var/zookeeper
clientPort=2181

세션 타임 = tickTime*2

zookeeper를 통한 bully알고리즘 구현 관련 블로그
https://www.joinc.co.kr/w/man/12/zookeeper/tutorial

리더 산출 알고리즘
http://web.cs.iastate.edu/~cs554/NOTES/Ch6-Election.pdf

* 비어있지 않은 노드는 삭제할 수 없다.