# skill-lab

새 Claude Code 스킬을 넣으면 시험하고 평가해서 «합격 / 수정 / 폐기» 를 정하는 저장소입니다. 여러 사람과 나눌 스킬을 둡니다.

혼자 쓰는 스킬은 [skill-lab-personal](https://github.com/yeochul-jeon/skill-lab-personal) 에서 먼저 시험하고, 괜찮으면 이곳으로 옮깁니다.

## 쓰는 법

Claude Code 를 이 폴더에서 열고 «이 스킬 시험해 줘» 라고 맡깁니다. 순서는 [CLAUDE.md](CLAUDE.md) 에 있습니다. 직접 돌리려면 다음 명령을 씁니다.

```sh
./lab check skills/<이름>          # 형식 검사. 모델을 부르지 않음
./lab eval  skills/<이름> open       # 열려야 할 때만 열리는지
./lab eval  skills/<이름> effect     # 스킬이 있을 때와 없을 때 비교
```

`lab eval` 은 모델을 부르므로 사용량이 듭니다. 실행마다 상한은 $3 이고 `--max-usd` 로 바꿉니다.

필요한 것: Claude Code(2.1.358 에서 확인), `python3`

## 스킬 폴더

```text
skills/<이름>/
├─ .claude-plugin/plugin.json
├─ skills/<이름>/SKILL.md
├─ cases.tsv     # 열려야 할 문장(open)과 열리면 안 될 문장(closed)
├─ evals/        # 효과 시험 사례
└─ RESULT.md     # 판정
```

## 결과

| 스킬 | 여는 시험 | 효과 시험 | 판정 |
|---|---|---|---|
| [explain-simply](skills/explain-simply/RESULT.md) | 10/10 | 형식은 적용됨, 이해도는 미확인 | 조건부 합격 |

## 한계

- 다른 스킬이 없는 깨끗한 환경에서 시험합니다. 스킬이 많이 깔린 환경에서는 덜 열릴 수 있습니다.
- 문장 10개로는 크게 고장 난 스킬을 거를 수 있을 뿐, 작은 개선은 증명하지 못합니다.
