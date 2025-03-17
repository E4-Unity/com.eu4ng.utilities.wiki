## SerializableDictionary

### 설명

유니티에서는 `Dictionary` 타입 직렬화를 기본적으로 지원히지 않기 때문에 `List` 타입을 사용하여 간접적으로 직렬화하였습니다.

### 예시 코드

```csharp
[SerializeField] SerializableDictionary<int, int> TestDictionary;
```

### 스크린샷

![Image](https://github.com/user-attachments/assets/f0c84e56-ed6b-468c-8e70-3313456215d7)