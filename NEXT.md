# 다음에 할 일 — 1.5.0 심사 대기 중

> 2026-12-02. 이전 판("1.4.0 올리기")은 **이미 끝나 있었다.** 1.4.0 은 2026-11-04 에
> 출시됐고 제품 페이지 언어도 한국어로 바뀌었다. 그런데 그 파일이 `스토어 = 1.3`,
> `업로드 = 아직 안 함` 에 멈춰 있어서, 그걸 믿고 출시된 1.4.0 에 빌드를 올리려다
> **"이전에 사용된 버전 번호입니다"** 로 막혔다.
>
> **교훈: 스토어 상태는 이 파일이 아니라 스토어에 물어볼 것.**
>
> ```bash
> curl -s "https://itunes.apple.com/lookup?bundleId=com.janerim.jipjungryeok&country=kr" \
>   | python3 -c "import json,sys; r=json.load(sys.stdin)['results'][0]; \
>     print(r['version'], r['currentVersionReleaseDate'], r['languageCodesISO2A'])"
> ```

## 지금 상태

| | |
|---|---|
| 스토어에 나가 있는 것 | **1.4.0** (2026-11-04 출시) · 제품 페이지 언어 `KO` |
| 심사 중 | **1.5.0 / 빌드 8** — 2026-12-02 제출 |
| 남은 것 | **없다. 심사 결과를 기다린다** |

1.5.0 에 든 것: **다이얼 한 바퀴 60분**(`4a89815`). 그게 전부다.

### 1.5.0 의 빌드 번호는 8·9 가 둘 다 소모됐다

`Distribute App` 을 두 번 눌렀다. 두 번째에 **Xcode 가 빌드 번호를 말없이 9 로
올려서** 보냈다 — 같은 버전 안에서 번호가 겹치면 거부당하기 때문에 Xcode 가
알아서 올리고, 경고를 띄우지 않는다. 기록은 아카이브가 들고 있다:

```bash
python3 -c "import plistlib,sys; \
  [print(x.get('uploadedBuildNumber'), x['uploadEvent'].get('date')) \
   for x in plistlib.load(open(sys.argv[1],'rb')).get('Distributions',[])]" \
  "$HOME/Library/Developer/Xcode/Archives/2026-12-02/Jipjungryeok 1.5.0 (8).xcarchive/Info.plist"
```

**두 번 다 같은 아카이브에서 나갔으므로 8 과 9 는 내용물이 같다** — 같은 커밋
(`7806c1a`), 같은 바이너리, 번호만 다르다. 로컬 아카이브와 `project.yml` 은 `8` 그대로다.
Xcode 는 올려 보내는 사본의 번호만 고쳐 쓰고 원본은 건드리지 않는다.

> **다음 릴리즈의 `CURRENT_PROJECT_VERSION` 은 `10` 부터 쓴다.** 1.5.0 안에서 8·9 가
> 나갔다. 올려 보낸 번호는 그 버전을 버려도 되살아나지 않는다.
>
> 그리고 Organizer 에서 업로드한 뒤에는 **`Submission Status` 의 `Build Number` 를 볼 것.**
> 목록의 `Version` 칸은 아카이브 이름이라 `1.5.0 (8)` 로 그대로 있고, 실제로 나간 번호는
> 오른쪽 패널에만 나온다.

### 못 쓰는 아카이브 셋

전부 `1.4.0` 이름이고 1.4.0 은 이미 출시됐다. **지우지 말 것** — 실패 사유가
`Info.plist` 의 `uploadEvent` 에 남아 있어서 나중에 원인을 찾을 때 쓴다.

| 아카이브 | 무엇 |
|---|---|
| `Jipjungryeok 1.4.0.xcarchive` | 빌드 5 재아카이브. `Redundant Binary` 로 실패 |
| `Jipjungryeok 1.4.0 (6).xcarchive` | 90분 다이얼. 안 올렸다 |
| `Jipjungryeok 1.4.0 (7).xcarchive` | 60분인데 버전이 1.4.0 이라 못 쓴다 |

---

## 1. 아카이브 — 완료

- [x] 아카이브 `2026-12-02/Jipjungryeok 1.5.0 (8).xcarchive`
- [x] `CFBundleShortVersionString` `1.5.0` · `CFBundleVersion` `8` 확인

## 2. 업로드 — 완료

- [x] Organizer → `1.5.0 (8)` → Distribute App → App Store Connect → Upload
      (22:38 빌드 8, 22:57 빌드 9)
- [x] 처리(Processing)

## 3. 1.5.0 버전 페이지 — 완료

- [x] `+` 버전 또는 플랫폼 → iOS **1.5.0**
- [x] 빌드 **8**
- [x] 이번 버전의 새로운 기능 ← [docs/appstore-metadata.md](docs/appstore-metadata.md) 의 1.5.0 블록
- [x] 스크린샷 — `~/Desktop/집중력-스크린샷-1.5.0/6.3인치_1206x2622/` 6장
- [x] 심사 메모 (캘린더 전체 접근 사유)
- [x] **심사 제출** — 2026-12-02

> 설명·키워드·프로모션 텍스트·부제는 1.4.0 때 넣은 것을 그대로 두었다.
> 문자 수 카운터로 대조했다 — 프로모션 `107`, 설명 `2,810`, 키워드 `29`.

## 4. 심사 결과

통과하면 **출시 설정을 확인할 것** — 자동 출시면 그대로 나가고, 수동이면
버전 페이지에서 `이 버전 출시` 를 눌러야 한다. 눌러야 하는 걸 모르고
며칠 세워 두기 쉽다.

나간 뒤에는 이 파일을 믿지 말고 스토어에 물어본다. 맨 위 `lookup` 이
`1.5.0` 을 돌려주면 끝난 것이다.

- [ ] 심사 통과
- [ ] 출시 (자동/수동 확인)
- [ ] `lookup` 으로 `1.5.0` 확인
- [ ] 확인되면 이 파일을 다음 버전용으로 비운다.
      그때 **`CURRENT_PROJECT_VERSION` 은 `10`** 이다

거절당하면 사유를 여기 적고, 고친 뒤 **빌드 10** 으로 다시 올린다.
9 는 이미 ASC 에 들어가 있어서 쓸 수 없다.

---

## 눈으로 못 본 것

> 2026-12-02, 6s 에서 **60분 다이얼은 봤다** — 1분 틱 60개가 750×1334 에서도
> 뭉개지지 않고, 상한도 60 에서 걸린다.

- **아이콘이 밝은 배경화면에서 묻히는지.** 크림 바탕으로 뒤집은 것은 `6272ebf` 의
  "밝은 아이콘은 홈 화면에서 묻힌다" 를 정면으로 되돌린 결정이다. 시뮬레이터로만 봤다
- **작은 화면(375×667)의 통계 화면.** 막대 92pt·달력 칸 50pt 는 iPhone 17 기준으로 맞췄다.
  과하면 그 숫자 두 개만 내리면 된다 — `Shared/WeekStrip.swift`, `MonthCalendarView.swift`
- **기록이 하나도 없는 사용자**의 통계 화면. 코드상 빈 상태는 다 처리돼 있다
- `returnToIdle()` 의 다이얼 당김. 90분으로 맞춰 둔 세션이 남아 있어야 보이므로
  업데이트 직후가 아니면 재현되지 않는다. 테스트로는 덮여 있다

## 그 밖에

- **책력 부제** 가 비어 있다. `나만의 독서 달력` 을 제안해 뒀다
- **책력 프로모션 텍스트**에 `하루하루가 쌓여 기록이 됩니다.` 를 넣는다.
  책력 저장소에는 문구 문서가 없어서 스토어에 직접 넣는다
- `claude/serene-meitner-1ib36g` 원격 브랜치가 머지된 채 남아 있다
- `ios15` 는 `8ab4aea` 까지 60분 다이얼이 들어가 있고 6s 에 설치됐다.
  이 브랜치는 스토어에 올리지 않는다 — [docs/ios15-branch.md](docs/ios15-branch.md)

## 참고

- 아이콘 시안 캔버스: https://claude.ai/artifact/6CNkCVe7YnR6MjByYGmfDf
  **다듬기 전 시안이다.** 최종본은 저장소의 PNG, 값은 [spec §10](docs/spec.md)
