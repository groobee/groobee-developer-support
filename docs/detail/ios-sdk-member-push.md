# iOS SDK 회원 정보 및 푸시 상태 연동

---

## 목차

1. [공통 호출 위치](#common-call-site)
2. [회원 정보 설정](#member-info)
3. [푸시 수신 동의 설정](#push-consent)
4. [푸시 동의 상태 조회](#push-consent-query)
5. [받은 푸시 저장·조회](#push-history)
6. [함께 보면 좋은 문서](#related-docs)

---

<a id="common-call-site"></a>
## 공통 호출 위치

그루비 메소드는 가급적이면 View 생성 시 한 번만 호출되는 `viewDidLoad()` 같은 곳에서 사용하시길 권합니다.  
InAppMessage를 사용하는 상태에서 화면전환 메소드나 버튼 기능처럼 여러 번 호출될 수 있는 곳에서 사용하면 오작동 가능성이 있습니다.

<a id="member-info"></a>
## 회원 정보 설정

운영 주의 사항:

- Groobee SDK는 회원 ID를 앱 재실행 후에도 유지합니다.
- 회원 ID는 외부인이 식별할 수 없는 값으로 전달하는 것을 권장합니다. (예: `MB0000012345` 형태)
- 앱 토큰/세션이 만료되어 로그아웃 될 때도 현재 상태에 맞게 `setServiceLogout()`를 호출해야 합니다.
- 푸시 관련 이력 역시 회원 ID와 함께 수집되므로, 푸시로 앱이 열릴 때도 로그인 상태 정합성을 맞춰야 합니다.
- 하이브리드 앱인 경우 스크립트에서 사용하는 회원아이디와 iOS 네이티브 모듈에서 사용하는 회원아이디가 동일해야 합니다.


### `setServiceLogin(memberId)`

Swift:

```swift
Groobee.getInstance().setServiceLogin(memberId: USER_ID_STRING)
```

Objective-C:

```objectivec
[[Groobee getInstance] setServiceLoginWithMemberId:USER_ID_STRING];
```

| 변수명 | 자료형 | 설명 | 예시             |
| --- | --- | --- |----------------|
| `USER_ID_STRING` | `String` | 회원아이디 | `MB0000012345` |

주의:

- 로그인 시에만 `setServiceLogin()`을 호출하면 기존에 이미 로그인되어 있던 사용자가 비회원 정보로 쌓일 수 있습니다. 회원/비회원에 대한 정확한 데이터를 수집하기 위해 호출 로직을 꼼꼼히 검토하세요.

설명:

- 그루비에 등록된 회원 ID에 한해서 타겟팅할 수 있게 되며, 그 대상으로 메시지를 전달할 수 있습니다.
- 동일한 기기에서 여러 사용자가 로그인하는 경우 최근 로그인한 사용자 한 명만 발송 대상으로 등록됩니다.

### `serviceLogout()`

Swift:

```swift
Groobee.getInstance().serviceLogout()
```

Objective-C:

```objectivec
[[Groobee getInstance] serviceLogout];
```

- 로그인했던 `memberId` 정보를 초기화하는 API입니다.


### `setUserInfo(id, grade, age, gender, type)`

Swift:

```swift
Groobee.getInstance().setUserInfo(
    id: MEMBER_ID,
    grade: GRADE,
    age: AGE,
    gender: GENDER,
    type: TYPE
)
```

Objective-C:

```objectivec
[[Groobee getInstance] setUserInfoWithId:MEMBER_ID
                                   grade:GRADE
                                     age:AGE
                                  gender:GENDER
                                    type:TYPE];
```

| 변수명 | 자료형 | 설명 | 예시             |
| --- | --- | --- |----------------|
| `id` | `String` | 회원아이디 | `MB0000012345` |
| `grade` | `String` | 회원등급 | `VIP`          |
| `age` | `String` | 연령대 | `20-30`        |
| `gender` | `String` | 성별 | `M`            |
| `type` | `String` | 회원유형 | `admin`        |

해당 정보는 세그먼트 생성 시 방문자 유형 조건 데이터로 등록됩니다.

### `setUserInfo(userInfo)`

`1.0.45` 버전부터 같은 명칭의 `setUserInfo` 오버로딩이 추가되었습니다.

```swift
let userInfo: [String: Any] = [
    "id": "M12345",
    "grade": "A",
    "age": "25",
    "gender": "M",
    "type": "Premium",
    "vendorCd": "V001",
    "point": "1000"
]

Groobee.getInstance().setUserInfo(userInfo: userInfo)
```

| 변수명 | 자료형 | 설명 | 비고                                  |
| --- | --- | --- |-------------------------------------|
| `userInfo` | `[String: Any]` | 필수 요청값: `id`, `grade`, `age`, `gender`, `type` / 추가값: `vendorCd`, `point`  | 추가값을 사용하려면 별도 설정이 필요합니다. Groobee 고객센터로 문의해주세요. |

### `memberDataClear()`

Swift:

```swift
Groobee.getInstance().memberDataClear()
```

Objective-C:

```objectivec
[[Groobee getInstance] memberDataClear];
```

- 세팅한 유저 정보를 초기화하는 API입니다.

### `setMemberJoin(memberId, screenId)`

Swift:

```swift
Groobee.getInstance().setMemberJoin(memberId: USER_JOIN_ID, screenId: SCREEN_ID)
```

Objective-C:

```objectivec
[[Groobee getInstance] setMemberJoinWithMemberId:USER_JOIN_ID
                                        screenId:SCREEN_ID
                                     clickButton:NULL];
```

| 변수명 | 자료형 | 설명 | 예시               |
| --- | --- | --- |------------------|
| `USER_JOIN_ID` | `String` | 회원가입 계정 | `MB0000012345`   |
| `SCREEN_ID` | `String` | 화면 식별 ID | `SCREEN_PAGE_01` |

- `setMemberJoin()` 호출은 회원가입 완료 시점에 해야 하며, 전환율 측정 후 통계에 노출됩니다.
- `SCREEN_ID`를 이용해 InAppMessage를 노출하거나 특정 화면 진입을 트리거로 메시지를 전달할 수 있습니다.

### `setPushToken(pushToken)`

Swift:

```swift
Groobee.getInstance().setPushToken(pushToken: TOKEN)
```

Objective-C:

```objectivec
[[Groobee getInstance] setPushTokenWithPushToken:TOKEN];
```

| 변수명 | 자료형 | 설명 | 예시 |
| --- | --- | --- | --- |
| `TOKEN` | `String` | FCM으로 발급받은 토큰 값 | `dKn1wgl63Gc:APA91bHXQsvS5…` |

- `setPushToken()` 호출은 FCM 토큰 생성 이후 시점에 해야 합니다.
- 수집된 토큰 기반으로 푸시 캠페인 메시지를 전달할 수 있습니다.

### `syncMemberAgreed(memberId)`

Swift:

```swift
Groobee.getInstance().syncMemberAgreed(memberId: memberId)
```

Objective-C:

```objectivec
[[Groobee getInstance] syncMemberAgreeWithMemberId:memberId];
```

| 변수명 | 자료형 | 설명 | 예시             |
| --- | --- | --- |----------------|
| `MEMBER_ID` | `String` | 회원아이디 | `MB0000012345` |

여러 기기에서 로그인한 회원에 대해 푸시 동의 상태를 동일하게 동기화하려는 경우 `syncMemberAgreed()`를 호출합니다.  
해당 함수는 `setServiceLogin()` 또는 `setMemberJoin()` 호출 이후에 호출해야 합니다.

예시:

- 1번 기기에서 푸시 동의를 거부한 고객이 2번 기기에서 푸시 동의를 수락한 경우  
  → 1번 기기에 해당하는 회원의 푸시 상태를 동의 수락 상태로 변경

<a id="push-consent"></a>
## 푸시 수신 동의 설정

아래 세 메소드는 각각 전체 푸시 / 광고 푸시 / 야간 푸시 수신 동의 상태를 SDK에 전달합니다.

> 세 값의 조합별 푸시 발송 결과는 [부록: 푸시 수신 동의 값 매트릭스](../appendix/push-agreement-matrix.md)에서 전체 경우의 수를 표로 확인할 수 있습니다.

### 공통 주의 사항

- 세 메소드 모두 **사용자가 설정에서 토글을 변경할 때뿐 아니라 현재 상태도 한 번 호출해 동기화**해야 합니다. 변경 시점에만 호출하면 초기값이 전달되지 않아 해당 사용자가 `false`로 집계될 수 있습니다.
- 설정 화면 진입 시 현재 상태를 한 번 동기화하고, 사용자가 토글을 변경할 때 다시 호출하는 방식을 권장합니다.

### `setPushAgreeAP(isPushAgreedAP)`

Swift:

```swift
Groobee.getInstance().setPushAgreeAP(isPushAgreedAP: IS_PUSH_AGGREED)
```

Objective-C:

```objectivec
[[Groobee getInstance] setPushAgreeAPWithIsPushAgreedAP:IS_PUSH_AGGREED];
```

| 변수명 | 자료형 | 설명 | 예시 |
| --- | --- | --- | --- |
| `IS_PUSH_AGGREED` | `Bool` | 푸시 사용 동의 허용 여부 | `true` or `false` |

- 이 값이 `false`인 사용자는 모든 푸시 발송 대상에서 제외됩니다.
- 그루비는 이 동의 여부를 기준으로 발송 대상을 만들어 푸시 메시지를 전송합니다.

### `setPushAgreeAA(isPushAgreedAA)`

Swift:

```swift
Groobee.getInstance().setPushAgreeAA(isPushAgreedAA: IS_ADVERTISING_PUSH_AGREED)
```

Objective-C:

```objectivec
[[Groobee getInstance] setPushAgreeAAWithIsPushAgreedAA:IS_ADVERTISING_PUSH_AGREED];
```

| 변수명 | 자료형 | 설명 | 예시 |
| --- | --- | --- | --- |
| `IS_ADVERTISING_PUSH_AGREED` | `Bool` | 광고 푸시 사용 동의 허용 여부 | `true` or `false` |

- 광고성 캠페인 발송 대상 필터링에 사용됩니다. 동의한 사용자에 한해 광고 메시지가 발송됩니다.

### `setPushAgreeAN(isPushAgreedAN)`

Swift:

```swift
Groobee.getInstance().setPushAgreeAN(isPushAgreedAN: IS_NIGHT_PUSH_AGREED)
```

Objective-C:

```objectivec
[[Groobee getInstance] setPushAgreeANWithIsPushAgreedAN:IS_NIGHT_PUSH_AGREED];
```

| 변수명 | 자료형 | 설명 | 예시 |
| --- | --- | --- | --- |
| `IS_NIGHT_PUSH_AGREED` | `Bool` | 야간 푸시 사용 동의 허용 여부 | `true` or `false` |

- 21시 이후 발송 대상 필터링에 사용됩니다. 발송 시간이 21시 이후인 메시지는 이 값이 `true`인 사용자에게만 발송됩니다.

<a id="push-consent-query"></a>
## 푸시 동의 상태 조회

### 동기식: `getPushAgreed(memberId)`

Swift:

```swift
let agreeds = Groobee.getInstance().getPushAgreed(memberId: MEMBER_ID)

if let agreeds = agreeds {
    isPush = agreeds.agreedAP
    isAdvert = agreeds.agreedAA
    isNight = agreeds.agreedAN
}
```

Objective-C:

```objectivec
Agreeds *agreeds = [[Groobee getInstance] getPushAgreedWithMemberId:MEMBER_ID];

if (agreeds != NULL) {
    isPush = agreeds.agreedAP;
    isAdvert = agreeds.agreedAA;
    isNight = agreeds.agreedAN;
}
```

| 변수명 | 자료형 | 설명 | 예시             |
| --- | --- | --- |----------------|
| `MEMBER_ID` | `String` | 회원아이디 | `MB0000012345` |

주의:

- `getPushAgreed()`는 동기 방식으로 통신하여 결과를 반환합니다.
- 인증 전 호출될 경우 `null`이 리턴될 수 있으므로 null 처리 예시가 필요합니다.

- 호출한 회원 아이디 기준으로 최근에 설정한 푸시 동의 상태를 조회하여 반환합니다.

### 비동기식(콜백): `getPushAgreed(memberId, responseAgreeds)`

Swift:

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    Groobee.getInstance().getPushAgreed(memberId: MEMBER_ID, responseAgreeds: self)
}

extension ViewController: ResponseAgreeds {
    func onSuccess(agreeds: GroobeeKit.Agreeds) {
        isPush = agreeds.agreedAP
        isAdvert = agreeds.agreedAA
        isNight = agreeds.agreedAN
    }

    func onFailed(exceptionMsg: String) { }
}
```

Objective-C:

```objectivec
@interface ViewController () <ResponseAgreeds>

- (void)viewDidLoad {
    [super viewDidLoad];
    [[Groobee getInstance] getPushAgreedWithMemberId:MEMBER_ID responseAgreeds:self];
}

- (void)onSuccessWithAgreeds:(Agreeds * _Nonnull)agreeds {
    isPush = agreeds.agreedAP;
    isAdvert = agreeds.agreedAA;
    isNight = agreeds.agreedAN;
}

- (void)onFailedWithExceptionMsg:(NSString * _Nonnull)exceptionMsg { }
```

| 변수명 | 자료형 | 설명 | 예시             |
| --- | --- | --- |----------------|
| `MEMBER_ID` | `String` | 회원아이디 | `MB0000012345` |
| `responseAgreeds` | `ResponseAgreeds` | 푸시 동의 정보 반환 | 콜백 객체          |

- `getPushAgreed()` 메소드를 비동기 방식으로 통신하여 결과를 반환합니다.
- 비동기 통신 결과 완료 시 연결한 callback listener로 전달합니다.
- 호출한 회원 아이디 기준으로 최근에 설정한 푸시 동의 상태를 조회하여 반환합니다.

<a id="push-history"></a>
## 받은 푸시 저장·조회

Groobee에서 보낸 푸시를 기기에 저장하고, 앱에서 목록으로 조회할 수 있습니다. 알림함 화면을 만들 때 사용합니다.  
이 기능은 SDK **1.1.16** 이상에서 제공됩니다.  
Flutter MethodChannel 예시에는 이 기능이 포함되어 있지 않습니다. Flutter 앱에서 사용하려면 네이티브 브리지를 직접 추가해야 합니다.

- 기본값은 꺼짐입니다. SDK 설정에서 켠 앱만 저장합니다.
- 목록은 기기에만 저장하며, 조회할 때 서버를 호출하지 않습니다.
- 최대 100건을 저장하고, 넘으면 오래된 것부터 삭제합니다.
- 보관 기간은 받은 시각 기준이며 기본 7일입니다. 1~90일로 설정할 수 있고, 범위를 벗어난 값은 1 또는 90으로 맞춥니다.

### 기능 켜기

`Groobee.configure()`에 넘기는 `GroobeeConfigBuilder`에 설정합니다.

Swift:

```swift
let groobeeConfig = GroobeeConfig.GroobeeConfigBuilder()
    .setServiceKey(serviceKey: serviceKey, bundleId: bundleID)
    .setPushNotiHistoryEnabled(true)
    .setPushNotiHistoryTerm(30)   // 보관 일수
    .build()

Groobee.configure(groobeeConfig: groobeeConfig)
```

Objective-C:

```objectivec
GroobeeConfig *groobeeConfig = [[[[[[GroobeeConfigBuilder alloc] init]
    setServiceKeyWithServiceKey:serviceKey bundleId:bundleId]
    setPushNotiHistoryEnabled:YES]
    setPushNotiHistoryTerm:30]
    build];

[Groobee configureWithGroobeeConfig:groobeeConfig];
```

### 필수 설정: Notification Service Extension과 App Group

앱이 백그라운드이거나 종료된 상태에서 받은 푸시는 Notification Service Extension에서 저장합니다. 아래 설정이 없으면 앱이 직접 받아 `didReceiveRemoteNotification(userInfo:)`로 전달한 푸시만 저장합니다.

1. [Notification Service Extension](../installation/installation-ios-sdk.md#rich-push)을 추가하고 `GroobeeNotification.getInstance().receiveService(...)`를 호출합니다.
2. 앱 타깃과 Service Extension 타깃의 `Signing & Capabilities`에 `App Groups`를 추가하고, 두 타깃에서 **같은 App Group**을 선택합니다.
3. 앱과 Service Extension의 `Info.plist` **양쪽**에 아래 항목을 추가합니다.

| Key | Type | Value |
| --- | --- | --- |
| `GROOBEE_APP_GROUP` | String | 2번에서 선택한 App Group ID (예: `group.com.example.app`) |

App Group을 설정하지 않은 상태에서 저장한 목록은, 나중에 App Group을 추가하면 조회되지 않습니다. 기능을 처음 켤 때 함께 설정하세요.

### 조회와 삭제

| 메소드 | 설명 |
| --- | --- |
| `getPushNotiHistory()` | 지금 로그인한 회원이 받은 푸시만 반환합니다. 로그아웃 상태면 회원 ID 없이 받은 푸시만 반환합니다. |
| `getPushNotiHistory(includeAllMembers)` | `true`면 이 기기에서 받은 전체를 반환합니다. `false`면 `getPushNotiHistory()`와 같습니다. |
| `clearPushNotiHistory()` | 회원과 관계없이 저장된 목록 전체를 삭제합니다. |

목록은 최근에 받은 것부터 정렬됩니다.  
조회와 삭제는 기기에 저장된 파일을 읽고 쓰므로 메인 스레드가 아닌 곳에서 호출하는 것을 권장합니다.

Swift:

```swift
// 지금 회원이 받은 푸시
let myPushes: [PushNotiHistoryItem] = Groobee.getInstance().getPushNotiHistory()

// 전체를 조회한 뒤 앱에서 회원 ID로 고르기 (지정한 회원 + 로그아웃 상태에서 받은 푸시)
let selected = Groobee.getInstance().getPushNotiHistory(true)
    .filter { $0.memberId == "MB0000012345" || $0.memberId.isEmpty }

// 전체 삭제
Groobee.getInstance().clearPushNotiHistory()
```

Objective-C:

```objectivec
// 지금 회원이 받은 푸시
NSArray<PushNotiHistoryItem *> *myPushes = [[Groobee getInstance] getPushNotiHistory];

// 전체를 조회한 뒤 앱에서 회원 ID로 고르기 (지정한 회원 + 로그아웃 상태에서 받은 푸시)
NSMutableArray<PushNotiHistoryItem *> *selected = [NSMutableArray array];
for (PushNotiHistoryItem *item in [[Groobee getInstance] getPushNotiHistory:YES]) {
    if ([item.memberId isEqualToString:@"MB0000012345"] || item.memberId.length == 0) {
        [selected addObject:item];
    }
}

// 전체 삭제
[[Groobee getInstance] clearPushNotiHistory];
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
| `receivedDtm` | `Int64` | 기기에서 받은 시각. 기기 시계 기준 Unix 밀리초입니다. |
| `memberId` | `String` | 푸시를 받을 때 SDK에 설정되어 있던 회원 ID. 로그아웃 상태에서 받았으면 빈 문자열입니다. |

값이 없는 문자열 항목은 빈 문자열입니다.

### 유의 사항

- 새 SDK를 적용하고 기능을 켠 뒤에 받은 푸시부터 저장합니다. 그 전에 받은 푸시는 조회할 수 없습니다.
- 회원별로 조회하려면 로그인·로그아웃 때 `setServiceLogin()`·`serviceLogout()`를 호출해 회원 ID를 SDK에 전달해야 합니다. SDK 설정(`configure`) 이후에 호출하세요.
- 기능을 끄면 SDK를 설정하는 시점에 저장된 목록을 삭제합니다.
- 서비스 키를 바꾸면 목록이 삭제되고, 로그인을 다시 전달할 때까지 새로 받는 푸시의 `memberId`가 비어 있습니다.
- 앱을 삭제하면 목록도 삭제됩니다.
- 기기와 앱 상태에 따라 SDK에 전달되지 않는 푸시는 목록에 남지 않습니다. 모든 발송 건이 저장된다고 가정하지 마세요.

<a id="related-docs"></a>
## 함께 보면 좋은 문서

- [iOS SDK 설치 가이드](../installation/installation-ios-sdk.md)
- [iOS SDK 행동 이력 수집](./ios-sdk-actions.md)
- [iOS SDK 하이브리드 앱 데이터 동기화](./ios-sdk-hybrid-sync.md)
- [부록: 푸시 수신 동의 값 매트릭스](../appendix/push-agreement-matrix.md)
