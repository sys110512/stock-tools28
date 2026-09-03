# 스킬 수정본 보관 폴더

claude.ai 스킬 라이브러리에 올려둔 커스텀 스킬의 **수정본**을 여기에 보관한다.

동기화된 스킬 사본(`~/.claude/skills/synced/`)은 세션이 끝나면 사라지고 다음 동기화 때 원본으로 덮어씌워진다. 그래서 수정은 여기서 하고, 완성된 폴더를 claude.ai 스킬 라이브러리에 업로드해 원본을 교체한다.

## 폴더

| 스킬 | 원본 skillId | 이번 수정 |
|---|---|---|
| `post-publication-verification` | `skill_0197PKtyxpTwobaPSn5ZiqCN` | 개인용 문서에 한해 7부(개인 의사결정 프레임)를 붙이는 6단계 신설. 사전 규칙의 트리거 날짜를 구글 캘린더에 등록하는 6-2 포함 |
| `sales-report-fact-verification` | `skill_01Q5oohjm8dfA5xewutNakud` | 법적 표현 스캔에 축 6(개인용 7부 유래 문장 혼입) 추가 |

두 스킬은 짝이다. 개인용 쪽을 열었으므로 판매용 쪽 필터도 같이 조였다. **한쪽만 올리지 않는다.**

## 업로드 방법

1. `dist/`의 zip 파일을 받는다 (없으면 아래 명령으로 다시 만든다)
2. claude.ai → 설정 → Skills(스킬)에서 같은 이름의 기존 스킬을 수정본으로 교체한다
3. 교체 후 Cowork 세션에서 스킬 설명이 갱신됐는지 확인한다

```bash
mkdir -p dist
cd .claude/skills
zip -r ../../dist/post-publication-verification.zip post-publication-verification
zip -r ../../dist/sales-report-fact-verification.zip sales-report-fact-verification
```

## 주의

- 업로드 전에 `SKILL.md`의 `description`을 손대지 않았는지 확인한다. 이 문장이 스킬 발동 조건이라, 바뀌면 엉뚱한 요청에서 뜨거나 필요할 때 안 뜬다.
- 개인용 7부는 **공개하지 않는 개인 기록 전용**이다. 스킬 자체가 3중 격리 장치(파일명 접미사·표지 배너·부 머리 경고문)를 강제하지만, 최종 확인은 사람이 한다.
