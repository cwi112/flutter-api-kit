# flutter_api_kit

API 호출마다 반복되는 `try/catch`와 오류 처리를 한곳에 모은 Flutter 패키지입니다. 상태관리 방식과 상관없이 쓸 수 있습니다.

## 구성

| 구성 | 하는 일 |
|---|---|
| `ApiClient` | 주소 · 공통 헤더 · 시간 제한을 한 번에 설정 (Dio) |
| `BaseRepository.safeCall` | 요청 → 상태 코드 확인 → 변환, 결과는 `Either<Failure, T>` |
| `Failure` | 서버 응답 오류 · 연결 오류 · 기타 오류를 구분 |
| `ParsingUtil` · `LoggerUtil` | JSON · 숫자 변환, 로그 |
| `context` 확장 | 안내 창, 확인 창, 토스트 |

## 설치

```yaml
dependencies:
  flutter_api_kit:
    git:
      url: https://github.com/cwi112/flutter-api-kit.git
      ref: main
```

## 사용 예

```dart
// 앱 시작 시 한 번
ApiClient.init(baseUrl: 'https://api.example.com');

// 요청과 변환만 작성
class UserRepository extends BaseRepository {
  Future<Either<Failure, User>> getUser(int id) => safeCall(
        () => client.get('/users/$id'),
        parser: (json) => User.fromJson(json),
      );
}

// 결과 처리
(await repository.getUser(1)).fold(
  (failure) => context.toast(failure.message),
  (user) => show(user),
);
```

GetX 화면 구조까지 필요하면 [getx_starter_kit](https://github.com/cwi112/getx-starter-kit)을 쓰면 됩니다.
