# KubeScope: 쿠버네티스에서 무슨 일이 언제 일어났는지 보는 도구

> 클러스터의 변화와 이벤트를 쌓아 두고, 장애가 났을 때 "언제부터, 얼마나, 그동안 무슨 일이" 를 시간 순서로 되짚게 해 주는 오픈소스 대시보드. 화면에서의 조회·변경은 모두 로그인한 사람의 쿠버네티스 권한으로만 한다.
> 2026-11-30 ~ · Go (agent, backend, live, binder) · React + TypeScript (web) · PostgreSQL · Helm/kustomize · 저장소 [`world-to-code/kube-scope`](https://github.com/world-to-code/kube-scope)

설치 방법과 설정 값은 [README](https://github.com/world-to-code/kube-scope#설치하기)에 있습니다. 이 위키는 각 부분이 어떻게 돌아가는지, 왜 그렇게 만들었는지, 만들면서 겪은 문제를 적습니다.

## 풀려는 문제

쿠버네티스는 "지금" 만 보여 줍니다. `kubectl get` 은 지금 상태, Event 는 1시간이면 사라지고, Pod 가 바뀌면 지난 Pod 의 상태도 같이 사라집니다. 그래서 장애가 지나간 뒤에는 이런 것을 알기 어렵습니다.

- 언제부터 나빴고 얼마나 이어졌는지
- 그 직전에 무엇이 바뀌었는지 (배포, `kubectl edit` 로 넣은 긴급 패치, ConfigMap, 노드)
- 배포 중에 잠깐 나는 정상적인 경고와 진짜 문제를 어떻게 가르는지

여기에 두 가지 운영 문제가 겹칩니다.

- **권한 나눠 주기**: 대시보드에 "보기·재시작·로그" 를 주려면 사람마다 kubeconfig 와 RBAC 을 따로 만들어야 합니다.
- **대시보드가 뒷문이 되는 문제**: 흔한 대시보드는 자기 ServiceAccount 의 강한 권한으로 API 서버를 부르므로, 대시보드가 뚫리면 클러스터가 뚫립니다.

## 구조

```mermaid
flowchart LR
  API[(API 서버)] -->|watch, 읽기만| AG[agent]
  AG -->|gRPC 배치 + ack| BE[backend]
  BE --> DB[(PostgreSQL<br/>관측·이벤트·권한·감사)]
  U([브라우저]) --> IN[인그레스]
  IN -->|/api/| BE
  IN -->|/api/v1/live/| LV[live]
  IN -->|그 밖| WEB[web]
  LV -->|사용자 신원으로<br/>impersonate| API
  BD[binder] -->|정해진 역할의<br/>RoleBinding만| API
  BD --- DB
  LV --- DB
  BE -. 선택 .-> X[Prometheus · Loki<br/>Tetragon · Hubble · GitHub]
```

부품은 하는 일과 권한이 겹치지 않게 나눴습니다.

- **agent**: 리소스와 Event 를 지켜보다가 바뀐 것만 보냅니다. 읽기만 하고 Secret 은 읽지 않습니다.
- **backend**: 받은 것을 저장하고 화면 API·로그인·MCP 를 맡습니다. 쿠버네티스 권한이 없습니다 (ServiceAccount 토큰도 마운트하지 않음).
- **live**: 로그, Secret 값, YAML, 바꾸기, 터미널처럼 저장하지 않는 일을 **로그인한 사람의 신원으로** 합니다.
- **binder**: 화면에서 준 권한을 쿠버네티스 RoleBinding 으로 맞춥니다.
- **web**: 정적 화면만 내보냅니다.

어떤 작업이든 KubeScope 권한과 쿠버네티스 RBAC 을 **둘 다** 통과해야 합니다. 자세한 것은 [권한 구조](권한-구조).

## 페이지

| 페이지 | 내용 |
|---|---|
| [권한 구조](권한-구조) | 부품별 권한, 사용자 신원, binder 와 admission 정책, 노드 작업, kubectl 터미널, Secret 다루기 |
| [수집과 기록](수집과-기록) | agent 가 무엇을 어떻게 보내는지, 시간 여행, 검색, 전체 종류 화면 |
| [장애 판정과 근거](장애-판정과-근거) | 배포 중 정상 전환을 걸러 내고 장애를 묶는 규칙, 원인 근거 |
| [통신 확인](통신-확인) | 네트워크 정책으로 계산한 통신 가능 여부와 막힌 관문 |
| [파드 보안 기준](파드-보안-기준) | baseline·restricted 를 걸면 거절될 워크로드와 고칠 설정 |
| [비용](비용) | 요청량과 사용량으로 추정한 한 달 비용, 줄일 곳, 버려진 저장소, 남는 노드 |
| [보안 관제](보안-관제) | 보안 기록을 한 형식으로 모으기, 탐지 규칙, 경보와 처리 |
| [재연과 보안 사건](재연과-보안-사건) | 장애·배포 재연, 격리된 파드의 사건 경과 (Tetragon·Hubble·Loki) |
| [채널과 챗봇](채널과-챗봇) | 알림함, 묻는 사람 권한을 넘지 않는 챗봇, 조치 버튼 |
| [YAML 편집](YAML-편집) | 쓰는 동안 키 추천, 문법·스키마 밑줄, 요청량·보안·참조 값 추천 |
| [MCP 연결](MCP-연결) | AI 에이전트가 읽는 도구 여덟 개와 토큰 |
| [여러 클러스터](여러-클러스터) | agent 만 깔아 한 곳에서 보기, 키로 정하는 클러스터, 상단 메뉴와 한눈에 |
| [배포 방식](배포-방식) | kustomize 원본 → Helm 차트, CI 검사, 차트 버전 규칙 |
| [겪은 문제](겪은-문제) | 만들고 운영하며 부딪힌 문제와 고친 방법 |

## 기술 선택

| 선택 | 이유 |
|---|---|
| Go | agent 와 backend 가 전송·정규화 코드를 함께 씁니다. client-go informer 를 그대로 씁니다 |
| PostgreSQL 하나 | 기본 보존이 7일이라 이 규모에서 충분합니다. 권한·감사와 관측을 한 트랜잭션으로 다룹니다 |
| impersonation | 사람마다 실제 ServiceAccount·토큰을 만들지 않고 이름만 대신합니다. 판단은 API 서버의 RBAC 이 합니다 |
| ValidatingAdmissionPolicy | 웹훅 서버 없이 API 서버 안에서 binder 와 사용자 신원을 한 번 더 좁힙니다 (쿠버네티스 1.30 이상) |
| kustomize 를 원본으로, Helm 은 생성 | 두 설치 방법의 결과가 늘 같게 합니다 ([배포 방식](배포-방식)) |
