# 게임 개발 · QA 포트폴리오

게임을 끝까지 진행할 수 있는지, 같은 문제가 다음 빌드에서 되풀이되는지 살펴본 프로젝트를 모았습니다.

[Project-1 운전석 테스트 케이스](qa/project-1.md) · [추온 전투·연출 테스트 케이스](qa/chuon.md) · [넥서스바 주문·정산 테스트 케이스](qa/nexusbar.md)

| 프로젝트 | 살펴볼 내용 |
|---|---|
| **넥서스바** · 1인칭 바텐더 시뮬레이션 | 게임플레이 프로그래밍과 QA 자동화 담당. 손님마다 다른 음료를 주문하도록 설계했지만 한 음료에 주문이 몰리던 사례를 다뤘습니다. 손님을 추가해도 같은 편중을 잡을 수 있도록 회귀 테스트를 추가했습니다. |
| **[봉담 안전지도 대작전](https://github.com/JJih129/bongdam)** · 웹 교육 RPG | 최종 보스가 등장하지 않는 문제를 수정한 뒤 5회 연속 완주한 배포 기록입니다. [브라우저에서 플레이](https://jjih129.github.io/bongdam/) · [검증 기록](https://github.com/JJih129/bongdam/commit/a610b1e27cc3f4710440b3345c843a4f92e5c5e8) |
| **[추온](https://github.com/JJih129/chuon-test)** · Unity 액션 게임 | 보스가 쓰러진 뒤 약 50초 동안 일어나지 못한 원인을 애니메이션 전환에서 찾은 사례입니다. [수정 내역](https://github.com/JJih129/chuon-test/commit/872760c8eaf0b9babc35ea2f80aa0acc7a7dc729) |
| **[큐트아이작](https://github.com/JJih129/CuteIssac)** · 2D 전투 프로토타입 | 관통탄이 같은 적을 두 번 때리는 경우와 재사용된 탄환이 첫 타격을 놓치는 경우를 나눠 테스트 시나리오로 정리했습니다. [투사체 코드](https://github.com/JJih129/CuteIssac/blob/main/Assets/Scripts/Combat/ProjectileLogic.cs) |
| **[Project-1 · BusDrive](qa/project-1.md)** · 버스 운전 게임 | 승차 승인 입력, 앞문·뒷문 표시등, 실내등 복구를 다룬 수동 회귀 테스트 8건. |
