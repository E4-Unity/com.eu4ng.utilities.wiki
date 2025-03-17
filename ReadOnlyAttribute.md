## ReadOnlyAttribute

### 설명

개발 편의성을 위한 인스펙터 창에 필드 값이 보이되 수정이 불가능한 어트리뷰트입니다.

### 예시 코드

```csharp
public class Test : MonoBehaviour
{
    [SerializeField, ReadOnly] int TestInt;
}
```

### 스크린샷

![Image](https://github.com/user-attachments/assets/073f1195-cbb6-418c-b551-f0c6f020f9ee)