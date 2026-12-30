# Android SDK 회원 정보 및 푸시 상태 연동

이 문서는 Android Native SDK와 Flutter Android SDK 공통 기준으로 회원 정보, 푸시 토큰, 푸시 동의 상태 관련 메소드들을 정리한 문서입니다.

Flutter 앱은 Dart에서 값을 준비한 뒤 Android `MethodChannel` 브리지를 통해 같은 메소드를 호출합니다.  
Flutter 브리지 구현은 [Flutter Android SDK MethodChannel 연동](./android-flutter-method-channel.md)을 참고하세요.

---

## 목차

1. [호출 위치 권장 사항](#call-location)
2. [회원 상태 연동](#member-status)
3. [회원 속성 연동](#member-attributes)
4. [회원가입 전환](#member-join)
5. [푸시 토큰 연동](#push-token)
6. [여러 기기 간 푸시 동의 동기화](#sync-member-agreed)
7. [푸시 수신 동의 설정](#push-agreement)
8. [푸시 동의 상태 조회](#push-agreement-lookup)
9. [받은 푸시 저장·조회](#push-history)
10. [함께 보면 좋은 문서](#related-docs)

---

<a id="call-location"></a>
## 주의사항

- Groobee 메소드는 가능하면 `onCreate()` 또는 `onActivityCreated()`처럼 한 번만 호출되는 지점에서 사용하세요.
- `onResume()`처럼 반복 호출되는 지점에서 사용하면 인앱메시지 동작과 충돌할 수 있습니다.

<a id="member-status"></a>
## 회원 상태 연동

| 메소드 | 설명 | 권장 호출 시점 | 주의 사항 |
| --- | --- | --- | --- |
| `setServiceLogin(userId)` | 회원 ID를 Groobee에 전달합니다. | 로그인 직후, 앱 시작 시 로그인 상태 복원 시점 | 로그인 시점에만 호출하면 이미 로그인되어 있던 사용자가 비회원 데이터로 집계될 수 있습니다. 회원/비회원에 대한 정확한 데이터를 수집하려면 호출 로직을 꼼꼼히 검토하세요. |
| `setServiceLogout()` | 현재 기기에 저장된 회원 ID를 제거합니다. | 로그아웃 직후, 세션 만료 직후 | 호출하지 않으면 비로그인 상태인데도 Groobee에서 로그인 사용자로 남을 수 있습니다. |

운영 주의 사항:

- Groobee SDK는 회원 ID를 앱 재실행 후에도 유지합니다.
- 회원 ID는 외부인이 식별할 수 없는 값으로 전달하는 것을 권장합니다. (예: `MB0000012345` 형태)
- 앱 토큰/세션이 만료되어 로그아웃 될 때도 현재 상태에 맞게 `setServiceLogout()`를 호출해야 합니다.
- 푸시 관련 이력 역시 회원 ID와 함께 수집되므로, 푸시로 앱이 열릴 때도 로그인 상태 정합성을 맞춰야 합니다.
- 하이브리드 앱인 경우 스크립트에서 사용하는 회원아이디와 Android 네이티브 모듈에서 사용하는 회원아이디가 동일해야 합니다.

<a id="member-attributes"></a>
## 회원 속성 연동

### `setMember(memberId, grade, gender, age, type)`

회원 속성 값을 개별 파라미터로 전달합니다.

| 파라미터 | 자료형 | 설명                   | 예시             |
| --- | --- |----------------------|----------------|
| `memberId` | `String` | 회원 아이디 (비식별정보 사용 권장) | `MB0000012345` |
| `grade` | `String` | 회원 등급                | `VIP`          |
| `gender` | `String` | 성별                   | `M`            |
| `age` | `String` | 연령대                  | `20-30`        |
| `type` | `String` | 회원 유형                | `admin`        |

- 하이브리드 앱인 경우 스크립트에서 `setMember()`로 전달하는 값과 동일한 값을 Android 네이티브 모듈에서도 전달해야 합니다.
- 모든 값은 필수입니다.
- 세그먼트 생성 시 방문자 유형 조건으로 사용됩니다.

### `setMember(mapOf(...))`

동일한 회원 속성을 `Map` 형태로 전달합니다.

| 키 | 자료형 | 설명 |
| --- | --- | --- |
| `id` | `String` | 회원 아이디 |
| `grade` | `String` | 회원 등급 |
| `gender` | `String` | 성별 |
| `age` | `String` | 연령대 |
| `type` | `String` | 회원 유형 |

- 위 키는 모두 필수입니다.

### `clearMemberData()`

- `setMember()`로 저장된 현재 기기의 회원 속성을 제거합니다.
- 로그인 상태 자체를 제거하려면 `setServiceLogout()`도 함께 검토하세요.

<a id="member-join"></a>
## 회원가입 전환

### `setMemberJoin(activity, userJoinId, screenId)`

회원가입 완료 시점에 호출해야 하는 메소드입니다.

| 파라미터 | 자료형 | 설명 |
| --- | --- | --- |
| `activity` | `Activity` | 호출하는 Activity |
| `userJoinId` | `String` | 회원가입한 계정 ID |
| `screenId` | `String` | 화면 식별 ID |

- 회원가입 전환을 통계에 반영합니다.
- `screenId`를 이용해 인앱메시지 노출이나 특정 화면 트리거 조건을 구성할 수 있습니다.

<a id="push-token"></a>
## 푸시 토큰 연동

### `setPushToken(token)`

| 파라미터 | 자료형 | 설명 |
| --- | --- | --- |
| `token` | `String` | FCM에서 발급받은 토큰 값 |

- FCM 토큰 생성 이후 시점에 호출해야 합니다.
- 푸시 캠페인 사용 시 사실상 필수입니다.

Flutter 앱은 Dart에서 FCM 토큰을 생성한 뒤 Android 브리지에 전달하는 형태로 사용합니다.

<a id="sync-member-agreed"></a>
## 여러 기기 간 푸시 동의 동기화

### `syncMemberAgreed(memberId)`

여러 기기에서 동일한 회원이 로그인하는 경우, 최근 기기 기준 푸시 동의 상태를 동기화할 때 사용합니다.

| 파라미터 | 자료형 | 설명 |
| --- | --- | --- |
| `memberId` | `String` | 회원 아이디 |

- `setServiceLogin()` 또는 `setMemberJoin()` 호출 이후에 실행해야 합니다.

<a id="push-agreement"></a>
## 푸시 수신 동의 설정

| 메소드 | 설명 |
| --- | --- |
| `setAgreedPush(isAgreed)` | 전체 푸시 사용 동의 상태를 전달합니다. 이 값이 `false`인 사용자는 모든 푸시 발송 대상에서 제외됩니다. |
| `setAgreedPushAdvertising(isAgreed)` | 광고성 푸시 수신 동의 상태를 전달합니다. 광고 캠페인 발송 대상 필터링에 사용됩니다. |
| `setAgreedPushNight(isAgreed)` | 야간 푸시 수신 동의 상태를 전달합니다. 21시 이후 발송 대상 필터링에 사용됩니다. |

> 세 값의 조합별 푸시 발송 결과는 [부록: 푸시 수신 동의 값 매트릭스](../appendix/push-agreement-matrix.md)에서 전체 경우의 수를 표로 확인할 수 있습니다.

### 공통 주의 사항

- 세 메소드 모두 **사용자가 토글을 변경할 때뿐 아니라 현재 상태도 한 번 호출해 동기화**해야 합니다. 변경 시점에만 호출하면 초기값이 전달되지 않아 해당 사용자가 `false`로 집계될 수 있습니다.
- 설정 화면 진입 시 현재 상태를 한 번 동기화하고, 사용자가 토글을 변경할 때 다시 호출하는 방식을 권장합니다.

<a id="push-agreement-lookup"></a>
## 푸시 동의 상태 조회

### 동기식: `getPushAgreed(memberId)`

- 최근 푸시 동의 상태를 동기 방식으로 조회합니다.
- 인증 전에 호출되면 `null`이 반환될 수 있으므로 null 처리가 필요합니다.

반환값에서 확인할 수 있는 값:

- `isPush`
- `isAdvert`
- `isNight`

### 비동기식: `getPushAgreed(memberId, callback)`

- 최근 푸시 동의 상태를 비동기 콜백으로 조회합니다.
- UI 스레드를 막지 않으려면 이 방식을 권장합니다.

Flutter 앱에서는 Android에서 응답을 JSON 문자열로 직렬화해 Dart로 넘기는 방식이 일반적입니다.  
구현 예시는 [Flutter Android SDK MethodChannel 연동](./android-flutter-method-channel.md)을 참고하세요.

<a id="push-history"></a>
## 받은 푸시 저장·조회

Groobee에서 보낸 푸시를 기기에 저장하고, 앱에서 목록으로 조회할 수 있습니다. 알림함 화면을 만들 때 사용합니다.  
이 기능은 SDK **1.0.93** 이상에서 제공됩니다.  
Flutter MethodChannel 예시에는 이 기능이 포함되어 있지 않습니다. Flutter 앱에서 사용하려면 네이티브 브리지를 직접 추가해야 합니다.

- 기본값은 꺼짐입니다. SDK 설정에서 켠 앱만 저장합니다.
- 목록은 기기에만 저장하며, 조회할 때 서버를 호출하지 않습니다.
- 최대 100건을 저장하고, 넘으면 오래된 것부터 삭제합니다.
- 보관 기간은 받은 시각 기준이며 기본 7일입니다. 1~90일로 설정할 수 있고, 범위를 벗어난 값은 1 또는 90으로 맞춥니다.

### 기능 켜기

`Groobee.configure()`에 넘기는 `GroobeeConfig.Builder`에 설정합니다.

Kotlin:

```kotlin
val groobeeConfig = GroobeeConfig.Builder()
    .setApiKey("발급받은_서비스키")
    .setPushNotiHistoryEnabled(true)
    .setPushNotiHistoryTerm(30)   // 보관 일수
    // 그 밖의 기존 설정

Groobee.configure(this, groobeeConfig.build())
```

Java:

```java
GroobeeConfig.Builder groobeeConfig = new GroobeeConfig.Builder()
        .setApiKey("발급받은_서비스키")
        .setPushNotiHistoryEnabled(true)
        .setPushNotiHistoryTerm(30);   // 보관 일수
        // 그 밖의 기존 설정

Groobee.configure(this, groobeeConfig.build());
```

### 조회와 삭제

| 메소드 | 설명 |
| --- | --- |
| `getPushNotiHistory()` | 지금 로그인한 회원이 받은 푸시만 반환합니다. 로그아웃 상태면 회원 ID 없이 받은 푸시만 반환합니다. |
| `getPushNotiHistory(includeAllMembers)` | `true`면 이 기기에서 받은 전체를 반환합니다. `false`면 `getPushNotiHistory()`와 같습니다. |
| `clearPushNotiHistory()` | 회원과 관계없이 저장된 목록 전체를 삭제합니다. |

목록은 최근에 받은 것부터 정렬됩니다.  
조회와 삭제는 기기에 저장된 파일을 읽고 쓰므로 메인 스레드가 아닌 곳에서 호출하는 것을 권장합니다.

Kotlin:

```kotlin
// 지금 회원이 받은 푸시
val myPushes: List<PushNotiHistoryItem> = Groobee.getInstance().getPushNotiHistory()

// 전체를 조회한 뒤 앱에서 회원 ID로 고르기 (지정한 회원 + 로그아웃 상태에서 받은 푸시)
val selected = Groobee.getInstance().getPushNotiHistory(true)
    .filter { it.memberId == "MB0000012345" || it.memberId.isEmpty() }

// 전체 삭제
Groobee.getInstance().clearPushNotiHistory()
```

Java:

```java
// 지금 회원이 받은 푸시
List<PushNotiHistoryItem> myPushes = Groobee.getInstance().getPushNotiHistory();

// 전체를 조회한 뒤 앱에서 회원 ID로 고르기 (지정한 회원 + 로그아웃 상태에서 받은 푸시)
List<PushNotiHistoryItem> selected = new ArrayList<>();
for (PushNotiHistoryItem item : Groobee.getInstance().getPushNotiHistory(true)) {
    if ("MB0000012345".equals(item.getMemberId()) || item.getMemberId().isEmpty()) {
        selected.add(item);
    }
}

// 전체 삭제
Groobee.getInstance().clearPushNotiHistory();
```

### `PushNotiHistoryItem` 항목

| 항목 | 자료형 | 설명 |
| --- | --- | --- |
| `title` | `String` | 푸시 제목 |
| `body` | `String` | 푸시 본문 |
| `imageUrl` | `String` | 이미지 URL |
| `deepLink` | `String` | 딥링크 |
| `urlLink` | `String` | 웹 링크 |
| `campaignKey` | `String` | 캠페인 키 |
| `sendDtm` | `String` | 발송 시각. 푸시에 담겨 온 문자열 그대로입니다. |
| `receivedDtm` | `long` | 기기에서 받은 시각. 기기 시계 기준 Unix 밀리초입니다. |
| `memberId` | `String` | 푸시를 받을 때 SDK에 설정되어 있던 회원 ID. 로그아웃 상태에서 받았으면 빈 문자열입니다. |

Java에서는 `getTitle()`, `getReceivedDtm()`과 같은 getter로 읽습니다. 값이 없는 문자열 항목은 빈 문자열입니다.

### 유의 사항

- 새 SDK를 적용하고 기능을 켠 뒤에 받은 푸시부터 저장합니다. 그 전에 받은 푸시는 조회할 수 없습니다.
- 회원별로 조회하려면 로그인·로그아웃 때 `setServiceLogin()`·`setServiceLogout()`를 호출해 회원 ID를 SDK에 전달해야 합니다. SDK 설정(`configure`) 이후에 호출하세요.
- 기능을 끄면 SDK를 설정하는 시점에 저장된 목록을 삭제합니다.
- 서비스 키를 바꾸면 목록이 삭제되고, 로그인을 다시 전달할 때까지 새로 받는 푸시의 `memberId`가 비어 있습니다.
- 앱을 삭제하면 목록도 삭제됩니다.
- 기기와 앱 상태에 따라 SDK에 전달되지 않는 푸시는 목록에 남지 않습니다. 모든 발송 건이 저장된다고 가정하지 마세요.
- FCM 서비스를 별도 프로세스(`android:process`)로 실행하는 구성은 지원하지 않습니다.

<a id="related-docs"></a>
## 함께 보면 좋은 문서

- [Android SDK 개요 및 캠페인](./android-sdk-overview.md)
- [Android SDK 행동 이력 수집](./android-sdk-actions.md)
- [Android Flutter SDK MethodChannel 연동](./android-flutter-method-channel.md)
- [부록: 푸시 수신 동의 값 매트릭스](../appendix/push-agreement-matrix.md)
