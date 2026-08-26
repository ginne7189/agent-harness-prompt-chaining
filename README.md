# Prompt Chaining Workflow

```text
회의록
→ 1단계: 사실·발언 추출
→ 2단계: 결정·할 일·담당자·기한 분류
→ 3단계: 보고서 작성
```

앞 단계의 출력이 다음 단계의 입력입니다. 단계의 순서를 바꾸지 않으며, 원문에서 확인하지 못한 값은 `확인 필요`로 남깁니다.

코드 실행 저장소가 아닙니다. [HARNESS-STRUCTURE.md](HARNESS-STRUCTURE.md)부터 열어 이 패턴의 역할·Contract·Policy·Tool·Skill 구성을 확인합니다.
