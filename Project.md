**프로젝트 설명** : [README](https://github.com/oiNeh/Monitoring#%EC%86%8C%EA%B0%9C)

**작업 부분**

[⤴️ #101  GCP 서버 배포 자동화`Merged`](https://github.com/oiNeh/Monitoring/pull/101)<br>
[⤴️ #55  연결 조회 기능 `Merged`](https://github.com/oiNeh/Monitoring/pull/55)<br>
[⤴️ #1 연결 조회 기능 lib 분리 `Merged`](https://github.com/oiNeh/tcp/pull/1)<br>
[⤴️ #27 tcp lib 테스트 `Merged`](https://github.com/oiNeh/tcp/pull/27)<br>
[⤴️ #25 비동기 작업 추가 `Merged`](https://github.com/oiNeh/tcp/pull/25)<br>

**배운 점** 

- 연결 망의 보안 설정에 따라 연결 확인 기능이 달라질 수 있습니다. 서버에서 ICMP 요청을 무시하는 설정을 하면 PING 확인을 할 수 없고 방화벽 설정으로 TCP(Socket) 요청을 막아 연결 확인을 할 수 없지만 서버가 웹 URL 확인이 가능하다면 HTTP 요청으로 연결 확인을 하여 방화벽을 피할 수 있다는 것을 알게 되었습니다.
- 서버와 클라이언트 중 비동기 작업을 선택하여 구현할 수 있습니다. 모니터링 실시간 구현은 제각각이라 정답은 없지만 화면에서 볼 수 있는 실시간 기능은 클라이언트에서 하는 게 맞다 생각 합니다. 서버에서 한다면 딜레이가 없게 구조를 설계 해야 가능합니다.
- 자바에서 제공되는 CompletableFutre을 사용해야 비동기 사용에 더 좋다는 것을 알게 되었습니다.  사용자가 스레드를 핸들링하여 비동기를 구현한다면 여러 버그가 나올 수 가 있지만 자바에 있는  CompletableFutre는 이미 검증된 코드이기 때문에 안전하고 여러 기능을 사용할 수 있는 이점이 있다는 것을 알게 되었습니다.

**어려웠던 점**

- 군대에서 Java만을 사용하는 상황에서 DB가 없지만 값을 저장하는 기능이 필요했습니다. 이에 대한 해결책으로 코드를 모르는 사람도 쉽게 변경 가능한 텍스트 파일에 정보를 저장하는 방식을 활용했습니다.
- 군대의 방화벽 보안 특성상 Java에서 지원하는 socket, inet 등을 사용한 연결 확인 작업이 불가능했습니다. 따라서 마감 기한도 없어 차선의 선택으로 프로세스 객체를 활용하여 OS에 직접 ping을 입력하는 방식을 사용했습니다.


