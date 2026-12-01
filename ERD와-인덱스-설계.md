FitSet API의 데이터베이스는 MySQL 8.4이고 테이블은 32개입니다. 이 문서는 테이블 구성을 먼저 설명하고, 자주 실행되는 조회마다 어떤 인덱스를 두었는지 정리합니다. 인덱스가 있을 때와 없을 때의 실행 계획을 로컬에서 직접 실행해 비교했고, 데이터베이스가 데이터를 읽는 방식이 어떻게 달라지는지를 중심으로 적었습니다.

전체 컬럼 정의는 저장소의 [`docs/erd.dbml`](https://github.com/asm-hangang/fitset-api/blob/develop/docs/erd.dbml)과 [`schema.sql`](https://github.com/asm-hangang/fitset-api/blob/develop/src/main/resources/db/schema.sql)에 있습니다.

## 1. 데이터 모델

테이블은 네 묶음으로 나뉩니다. 아래 그림은 묶음 사이의 관계를 보여 주는 개념도이고, 컬럼과 일부 테이블은 생략했습니다.

```mermaid
erDiagram
    social_user ||--|| user_profile : "프로필"
    social_user ||--o{ follow : "팔로우"
    social_user ||--o{ workout_history : "기록"
    workout_history ||--o{ workout_exercise_history : "종목"
    workout_exercise_history ||--o{ workout_exercise_set_history : "세트"
    exercise ||--o{ workout_exercise_history : "수행 종목"
    exercise ||--o{ exercise_muscle : "근육"
    workout_history ||--|| feed : "기록 하나에 피드 하나"
    feed ||--o{ feed_like : "좋아요"
    feed ||--o{ feed_comment : "댓글"
    feed_comment ||--o{ feed_comment_like : "댓글 좋아요"
    feed ||--o| feed_fan_out_outbox : "전달할 일"
```

| 묶음 | 테이블 | 담는 것 |
| --- | --- | --- |
| 사용자 | `social_user`, `user_profile`, `user_setting`, `follow`, `user_block` | 계정, 프로필, 설정, 팔로우와 차단 |
| 종목 | `exercise`, `muscle`, `equipment`, `exercise_muscle` | 관리자가 등록하는 종목 정보 |
| 기록 | `workout_history` → `workout_exercise_history` → `workout_exercise_set_history` | 완료한 운동. 기록, 종목, 세트의 세 단계 |
| 피드 | `feed`, `feed_like`, `feed_comment`, `feed_comment_like`, `feed_fan_out_outbox` | 기록을 공유한 글과 반응 |

루틴은 기록과 같은 세 단계(`workout_template` 계층)로 저장합니다. 알림, 신고, 관리자 테이블은 이 문서에서 다루지 않습니다.

모델에서 미리 알아 둘 점은 세 가지입니다.

- **식별자는 UUID입니다.** 모든 테이블의 기본 키는 `BINARY(16)`이고, 애플리케이션이 생성 시각 순서로 늘어나는 UUID를 만들어 넣습니다. 앱이 오프라인에서 만든 기록을 나중에 보내는 경우가 있어서, 기록과 루틴에는 앱이 만든 식별자 `client_id`도 함께 저장합니다.
- **피드는 기록을 복사하지 않습니다.** `feed`에는 글 내용과 공개 범위만 있습니다. 제목, 운동 시간, 종목은 `workout_id`로 연결된 기록에서 읽어 응답에 넣습니다.
- **기록과 루틴은 지워도 행이 남습니다.** `deleted_at`에 시각만 적습니다. 다른 기기가 동기화할 때 삭제된 사실을 알아야 하기 때문입니다.

## 2. 데이터베이스가 데이터를 읽는 네 가지 방식

인덱스를 설명하기 전에 용어 네 개를 정리합니다. 뒤에 나오는 모든 비교는 이 네 가지 가운데 무엇이 무엇으로 바뀌었는지에 관한 이야기입니다.

![접근 패턴 네 가지](images/access-patterns.png)

위 그림은 네 가지 방식을 나타낸 개념도입니다. 인덱스는 트리 구조입니다. 맨 위의 루트에서 가지를 거쳐 내려가면 맨 아래의 리프에 도착하고, 리프에는 값이 정렬된 순서로 줄지어 있습니다. 그림의 굵은 선은 데이터베이스가 읽는 경로입니다.

- **Scan**: 리프를 맨 앞이나 맨 뒤에서부터 순서대로 읽습니다. 끝까지 읽으면 읽는 양이 테이블의 전체 행 수에 비례합니다. 필요한 만큼 읽고 중간에 멈출 수 있는 경우도 있습니다(4.5).
- **Seek + Range Scan**: 트리를 타고 내려가 시작 위치를 찾고(Seek), 거기서부터 필요한 범위만 이어서 읽습니다(Range Scan). 읽는 양이 결과 행 수에 비례합니다.
- **Lookup**: 인덱스에 없는 컬럼이 필요하면 테이블 행을 찾아가 읽습니다. MySQL의 InnoDB는 테이블 자체가 기본 키 순서로 정렬된 트리(클러스터 인덱스)이고, 다른 인덱스(보조 인덱스)는 리프에 기본 키를 갖고 있습니다. 그래서 Lookup 한 번은 기본 키로 트리를 한 번 더 타는 일입니다. 행마다 한 번씩 일어나므로 행이 많으면 가장 비싼 단계가 됩니다.
- **Covering Index**: 조회에 필요한 컬럼이 인덱스에 모두 있는 경우입니다. 인덱스의 종류가 아니라 조회와 인덱스가 맞아떨어진 상태를 가리킵니다. Lookup이 생기지 않습니다.

MySQL의 실행 계획(`EXPLAIN`)에서는 다음과 같이 보입니다.

| 방식 | `type` 열 | `Extra` 열 |
| --- | --- | --- |
| Scan | `ALL`(테이블 전체), `index`(인덱스 전체) | |
| Seek + Range Scan | `range`, `ref`, `const` | |
| Lookup이 있음 | | `Using index`가 없음 |
| Covering Index | | `Using index` |

## 3. 측정 방법

운영 데이터베이스가 아니라 로컬에 같은 스키마를 만들어 측정했습니다.

| 항목 | 내용 |
| --- | --- |
| 환경 | 로컬 Docker의 MySQL 8.4.13, 버퍼 풀 6GB. 데이터가 모두 메모리에 올라온 상태 |
| 데이터 | 사용자 10만 명, 팔로우 100만 건, 기록 100만 건, 피드 100만 건, 세트 600만 건 |
| 조회 | 애플리케이션이 실행하는 쿼리를 SQL로 옮긴 것. 한 페이지는 21건 |
| 측정값 | `EXPLAIN`의 실행 계획, 읽은 인덱스 항목 수(`Handler_read_*` 상태 값), `EXPLAIN ANALYZE`의 실행 시간 |

"인덱스가 없을 때"는 인덱스가 전혀 없는 상태가 아닙니다. MySQL은 외래 키 컬럼에 인덱스를 자동으로 만들기 때문에, 그 단일 컬럼 인덱스만 남긴 상태를 비교 기준으로 삼았습니다.

실행 시간은 같은 쿼리를 세 번 실행한 뒤 한 번 더 잰 값입니다. 로컬 장비에서 잰 값이므로 절대값보다 전후의 차이를 봐 주시기 바랍니다.

## 4. 조회 패턴과 인덱스

인덱스는 테이블을 보고 정하지 않았습니다. 화면이 실제로 실행하는 조회를 먼저 적고, 그 조회가 읽는 양을 줄이는 방향으로 정했습니다.

| # | 조회 | 인덱스 | 접근 패턴의 변화 | 실행 시간 |
| --- | --- | --- | --- | --- |
| 1 | 피드 | `feed (user_id, created_at, visibility)` | Lookup 50,014번 → Covering Index | 54.2ms → 13.4ms |
| 2 | 주간 볼륨 랭킹 | `workout_history (started_at, user_id, total_volume, deleted_at)` | Scan 100만 건 → Seek + Range Scan, Covering Index | 840ms → 7.67ms |
| 3 | 개인 최고 기록 | `workout_exercise_set_history (user_id, exercise_id, record_value)` | 조인 세 단계 → Seek + Range Scan | 6.66ms → 1.49ms |
| 4 | 팔로워 목록 | `follow (followee_id, created_at)` | 2만 건 읽고 정렬 → 21건만 읽음 | 10.6ms → 0.83ms |
| 5 | 추천 사용자 | `user_profile (follower_count DESC, user_id)` | Scan 10만 건과 정렬 → 22건만 읽음 | 23.3ms → 0.01ms |
| 6 | 재전송된 저장 요청 | `workout_history (user_id, client_id)` 유니크 | Seek 1번 | |

### 4.1 피드

**조회:** 나와 내가 팔로잉한 사용자의 글을 최신순으로 한 페이지 읽습니다. 다른 사람의 글은 공개 범위가 맞는 것만 보입니다.

```sql
select f.id from feed f
where f.user_id in (:나와 팔로잉)
  and (f.user_id = :나 or f.visibility in (:볼 수 있는 범위))
order by f.created_at desc, f.id desc
limit 21
```

**인덱스:** `idx_feed_user_created_visibility (user_id, created_at, visibility)`

**실행 계획:** 팔로잉이 5,000명인 사용자로 측정했습니다. 후보 글은 50,010건입니다.

![피드 인덱스 전후](images/feed-covering.png)

| 인덱스 | `type` | `Extra` | 읽은 인덱스 항목 | Lookup | 실행 시간 |
| --- | --- | --- | ---: | ---: | ---: |
| `(user_id)` | `range` | Using index condition; Using where; Using filesort | 50,014 | 50,014번 | 54.2ms |
| `(user_id, created_at)` | `range` | Using index condition; Using where; Using filesort | 50,010 | 50,010번 | 52.5ms |
| `(user_id, created_at, visibility)` | `range` | Using where; **Using index**; Using filesort | 50,010 | 없음 | 13.4ms |

세 경우 모두 작성자마다 Seek 한 번으로 구간을 찾아 읽습니다. 읽은 인덱스 항목 수도 약 5만 개로 거의 같습니다. 차이는 Lookup에서 납니다. 공개 범위(`visibility`)가 인덱스에 없으면 후보 약 5만 건 각각에 대해 테이블 행을 찾아가야 합니다. `visibility`를 인덱스에 넣자 Covering Index가 되어 Lookup이 사라졌고, 실행 시간은 54.2ms에서 13.4ms로 줄었습니다.

`visibility`는 값이 두 종류뿐이어서 행을 거의 걸러 내지 못합니다. 조건으로 범위를 좁히려고 넣은 컬럼이 아닙니다. Lookup을 없애려고 넣은 컬럼입니다. 그래서 인덱스의 맨 뒤에 두었습니다.

팔로잉이 10명인 사용자는 후보가 110건뿐이어서 0.09ms에서 0.03ms로 바뀌었습니다. 이 인덱스는 팔로잉이 많은 사용자를 위한 것입니다.

**두지 않은 인덱스:** `created_at` 단독 인덱스는 만들지 않았습니다. 이 인덱스를 추가해 실행해 보니 옵티마이저가 계획을 바꿨습니다. 작성자별로 찾는 대신, `created_at` 인덱스를 최신부터 거꾸로 읽으면서 팔로잉의 글이 21건 모일 때까지 진행합니다.

![created_at 단독 인덱스의 경로](images/created-at-trap.png)

| 팔로잉 5,000명의 상태 | `created_at` 인덱스가 있을 때 | 없을 때(지금) |
| --- | --- | --- |
| 최근에 글을 씀 | 인덱스 항목 378개, 0.21ms | 50,010개, 13.4ms |
| 모두 1년 전에만 글을 씀 | 인덱스 항목 950,105개, 413ms | 50,020개, 17.9ms |

팔로잉한 사용자가 최근에 글을 썼다면 거꾸로 읽는 쪽이 더 빠릅니다. 하지만 글이 오래됐다면 피드 100만 건을 거의 다 읽습니다. 지금 인덱스는 어느 경우든 후보 5만 건만 읽습니다. 저희는 가장 빠른 경우의 속도보다 가장 느린 경우가 정해져 있는 쪽을 선택했습니다.

**대가:** 관리자 화면의 전체 피드 목록은 최신순 인덱스가 없어 정렬 비용을 치릅니다. 그리고 Covering Index가 되어도 후보 5만 건을 읽고 정렬하는 일은 남습니다. 이 부분은 5장에서 다룹니다.

### 4.2 랭킹 집계

**조회:** 이번 주 또는 이번 달에 시작한 기록을 사용자별로 합산해 순위를 매깁니다. 볼륨 랭킹은 `total_volume`의 합을, 운동 시간 랭킹은 `active_duration`의 합을 씁니다.

**인덱스:** `idx_workout_history_started_at (started_at, user_id, total_volume, deleted_at)`

**실행 계획:** 기록 100만 건 가운데 한 주에 해당하는 것은 19,510건입니다.

아래 그림은 인덱스에 따라 읽는 범위가 어떻게 달라지는지 보여 줍니다.

![랭킹 집계 인덱스 전후](images/ranking-index.png)

| 인덱스 | 조회 | `type` | `Extra` | 읽은 항목 | 실행 시간 |
| --- | --- | --- | --- | ---: | ---: |
| 없음 | 주간 볼륨 | `index` | Using where | 1,000,100 | 840ms |
| `(started_at)` | 주간 볼륨 | `range` | Using index condition; Using where | 19,510 + Lookup | 13.5ms |
| 지금 인덱스 | 주간 볼륨 | `range` | Using where; **Using index** | 19,510 | 7.67ms |
| `(started_at)` | 월간 볼륨 | `range` | Using index condition; Using where | 66,323 + Lookup | 46.8ms |
| 지금 인덱스 | 월간 볼륨 | `range` | Using where; **Using index** | 66,323 | 26.7ms |
| 지금 인덱스 | 주간 운동 시간 | `range` | Using index condition | 19,120 + Lookup | 12.8ms |

변화는 두 단계입니다. 첫째, `started_at`을 인덱스의 맨 앞에 두자 Scan이 Seek + Range Scan으로 바뀌었습니다. 랭킹은 사용자로 먼저 좁힐 수 없고 기간으로만 걸러야 하기 때문에 `started_at`이 맨 앞이어야 합니다. 100만 건을 읽던 조회가 19,510건만 읽게 됐습니다. 둘째, 합산에 필요한 컬럼을 인덱스에 넣자 Covering Index가 되어 실행 시간이 다시 절반 가까이 줄었습니다.

`total_volume`도 이 조회를 위해 만든 컬럼입니다. 볼륨은 세트의 중량과 횟수를 곱해 더한 값입니다. 랭킹을 조회할 때마다 세트 행을 읽지 않도록, 기록을 저장하거나 고칠 때 볼륨을 계산해 기록 행에 적어 둡니다.

**대가:** 운동 시간 랭킹은 `active_duration`이 인덱스에 없어 Lookup이 남아 있습니다(표의 마지막 줄). 인덱스에 컬럼을 더 넣으면 기록을 저장할 때 쓰는 양이 늘어나므로, 볼륨 랭킹에 필요한 컬럼까지만 넣었습니다.

### 4.3 개인 최고 기록

**조회:** 사용자가 수행한 종목마다 가장 좋은 세트 하나를 찾습니다.

**인덱스:** `idx_workout_exercise_set_history_record (user_id, exercise_id, record_value)`

세트 테이블에는 원래 사용자와 종목이 없습니다. 사용자는 두 단계 위의 기록에, 종목은 한 단계 위에 있습니다. 저희는 `user_id`와 `exercise_id`를 세트 행에 내려 적고 인덱스를 만들었습니다.

**실행 계획:** 두 방식을 비교했습니다. 하나는 컬럼을 내려 적지 않고 기록 → 종목 → 세트 순서로 조인하는 방식입니다. 다른 하나는 지금 방식입니다. 종목 5개의 최고 기록을 찾았습니다.

아래 그림은 기록이 2,000건인 사용자에서 두 방식이 읽는 경로를 비교한 것입니다.

![개인 최고 기록의 두 가지 경로](images/record-index.png)

| 사용자 | 방식 | 읽은 인덱스 항목 | 실행 시간 |
| --- | --- | ---: | ---: |
| 기록 10건 | 조인 | 115 | 0.09ms |
| 기록 10건 | 지금 인덱스 | 164 | 0.13ms |
| 기록 2,000건 | 조인 | 14,857 | 6.66ms |
| 기록 2,000건 | 지금 인덱스 | 2,051 | 1.49ms |

기록이 10건인 사용자는 두 방식 모두 0.2ms 안에 끝나고, 조인 방식이 조금 더 적게 읽습니다. 차이는 기록이 쌓인 사용자에게서 납니다. 조인 방식은 그 사용자의 기록과 종목을 모두 거친 뒤에야 찾는 종목의 세트에 도달합니다. 읽는 양이 사용자의 전체 기록 수에 비례합니다. 지금 인덱스는 찾는 종목의 세트 구간으로 바로 Seek합니다. 읽는 양이 그 종목의 세트 수에만 비례합니다.

`record_value`는 종목 유형이 달라도 같은 방식으로 비교하려고 만든 컬럼입니다. 중량과 횟수를 기록하는 종목에는 한 번에 들 수 있는 최대 중량의 추정값(1RM, Epley 공식으로 계산)을 넣습니다. 맨몸 종목에는 횟수를, 시간 종목에는 수행 시간을 넣습니다.

**대가:** 사용자 식별자(`user_id`)와 종목 식별자(`exercise_id`)가 상위 테이블과 세트 테이블 두 곳에 있습니다. 그리고 지금 쿼리는 이 인덱스에 의존합니다. 인덱스를 지우고 같은 쿼리를 실행하면 기록 100만 건을 모두 읽는 계획이 선택되어 4,077ms가 걸렸습니다.

### 4.4 팔로워와 팔로잉 목록

**조회:** 나를 팔로우한 사용자를 최근 팔로우한 순으로 한 페이지 읽습니다. 피드는 내가 팔로잉한 사용자의 id 전체를 읽습니다.

**인덱스:** `idx_follow_followee_created_at (followee_id, created_at)`, `uk_follow (follower_id, followee_id)`

**실행 계획:** 팔로워가 2만 명인 사용자의 팔로워 목록 첫 페이지입니다.

![팔로워 목록 인덱스 전후](images/follower-index.png)

위 그림처럼 인덱스에 `created_at`이 있으면 읽는 범위가 구간의 끝 21건으로 줄어듭니다.

| 인덱스 | `Extra` | 읽은 인덱스 항목 | 실행 시간 |
| --- | --- | ---: | ---: |
| `(followee_id)` | Using index condition; Using where; Using filesort | 20,005 | 10.6ms |
| `(followee_id, created_at)` | Using where; Backward index scan | 21 | 0.83ms |

여기서는 정렬이 사라진 것이 핵심입니다. `followee_id`만 인덱스에 있으면 팔로워 2만 건을 모두 읽어 정렬한 뒤 21건을 고릅니다. `created_at`을 뒤에 붙이면 인덱스 안에서 이미 시간순으로 정렬되어 있습니다. 끝에서부터 21건만 읽으면 됩니다. Lookup은 남아 있지만 21번뿐입니다.

팔로잉 id 목록은 유니크 제약 `uk_follow`가 맡습니다. 필요한 값이 `followee_id` 하나이고 그 값이 인덱스에 있으므로 Covering Index입니다. 5,001건을 읽는 데 0.48ms가 걸렸습니다. 이 제약은 같은 사람을 두 번 팔로우하는 동시 요청도 막습니다.

### 4.5 추천 사용자

**조회:** 팔로워가 많은 순으로 사용자를 한 페이지 읽습니다.

**인덱스:** `idx_user_profile_follower_count (follower_count DESC, user_id)`

**실행 계획:**

아래 그림은 인덱스 전후로 읽는 양을 비교한 것입니다.

![추천 사용자 인덱스 전후](images/recommend-index.png)

| 인덱스 | `type` | `Extra` | 읽은 항목 | 실행 시간 |
| --- | --- | --- | ---: | ---: |
| 없음 | `ALL` | Using where; Using filesort | 100,021 | 23.3ms |
| 지금 인덱스 | `index` | Using where | 22 | 0.01ms |

`type`이 `index`이므로 분류로는 Scan입니다. 하지만 인덱스가 정렬 순서와 같아서, 앞에서부터 읽다가 한 페이지가 차면 멈춥니다. 같은 Scan이어도 10만 건을 읽고 정렬하는 것과 22건만 읽고 멈추는 것은 다릅니다. 접근 방식의 이름보다 실제로 읽은 양을 봐야 합니다.

팔로워 수를 조회할 때마다 세지 않도록 `user_profile.follower_count` 컬럼에 적어 둡니다. 팔로우, 언팔로우, 차단, 탈퇴가 일어나면 같은 트랜잭션에서 이 값을 함께 고칩니다.

**대가:** 값이 어긋날 수 있어서 하루 한 번 `follow`를 다시 세어 보정합니다.

### 4.6 재전송된 저장 요청

**조회:** 앱은 응답을 받지 못하면 같은 기록을 다시 보냅니다. 서버는 이미 저장한 기록인지 확인해야 합니다.

**인덱스:** `uk_workout_history_client (user_id, client_id)` 유니크

**실행 계획:** `type`은 `const`이고 읽은 인덱스 항목은 1개입니다. 값 하나를 찾는 Seek입니다.

![값 하나를 찾는 Seek](images/client-seek.png)

조회만으로는 동시에 도착한 두 요청을 막지 못하므로 유니크 제약을 함께 둡니다. 지운 기록도 제약에 남아, 지운 뒤 재전송된 요청이 기록을 되살리지 않습니다. 좋아요(`feed_like`), 댓글 좋아요, 신고에도 같은 이유로 유니크 제약이 있습니다.

## 5. 인덱스로 풀지 않은 조회

인덱스는 읽는 양을 줄이지만 없애지는 못합니다. 팔로잉이 5,000명인 측정 사례에서는 Covering Index가 되어도 피드 조회마다 후보 약 5만 건을 읽고 정렬합니다. 부하 테스트에서 병목으로 드러난 세 가지는 미리 계산한 값으로 풀었습니다. 피드와 좋아요·댓글 수의 구조는 [부하 테스트와 성능 개선](부하-테스트와-성능-개선)에서, 랭킹의 구조는 [README의 주요 기능 설계](https://github.com/asm-hangang/fitset-api#-주요-기능-설계)에서 설명합니다.

| 조회 | 인덱스로 부족한 이유 | 대신 쓴 방법 |
| --- | --- | --- |
| 피드 | 조회마다 팔로잉 수만큼 구간을 읽고 정렬함 | 글을 쓸 때 팔로워의 Redis 타임라인에 id를 미리 넣음 |
| 좋아요·댓글 수 | 조회마다 세면 비용이 들고, 세지 않으려고 컬럼에 직접 더하면 인기 글 한 행에 쓰기가 몰림 | Redis에서 증감하고 1분마다 `feed` 컬럼에 반영 |
| 랭킹 | 조회마다 기간 전체를 합산함 | Redis 보드에 점수를 두고 기록이 바뀐 사용자만 갱신 |

세 방법 모두 Redis를 다시 만들 수 있는 사본으로 씁니다. Redis에 값이 없거나 연결할 수 없으면 4장의 인덱스로 같은 답을 만듭니다. 인덱스는 폴백 경로와 재구축 작업을 받치고 있습니다.

## 6. 남은 한계

- 운동 시간 랭킹에는 Lookup이 남아 있습니다.
- 관리자 전체 피드 목록은 정렬 비용을 치릅니다.
- 측정은 데이터가 모두 메모리에 있는 상태에서 했습니다. 데이터가 메모리보다 커져 디스크에서 읽게 되면 Lookup의 비용은 여기서 잰 것보다 커집니다.
- 측정 데이터는 사용자마다 기록 수가 같도록 만들었습니다. 실제 데이터는 사용자마다 편차가 크므로 수치가 달라질 수 있습니다.

## 7. 정리

인덱스는 조회 패턴에서 출발해 정했습니다. 범위를 좁히는 컬럼을 맨 앞에 두어 Scan을 Seek으로 바꿨습니다. 정렬 기준을 그 뒤에 붙여 정렬을 없앴습니다. 조회에 필요한 나머지 컬럼을 마지막에 넣어 Lookup을 없앴습니다. 조인이나 집계가 필요한 값은 `total_volume`, `record_value`, `follower_count`처럼 쓰는 시점에 계산해 컬럼으로 두었습니다.

만들지 않은 인덱스도 측정으로 확인했습니다. `created_at` 단독 인덱스는 빠른 경우를 더 빠르게 만들지만, 느린 경우를 413ms까지 느리게 만듭니다. 인덱스를 하나 더하는 일은 옵티마이저에게 선택지를 하나 더 주는 일입니다.
