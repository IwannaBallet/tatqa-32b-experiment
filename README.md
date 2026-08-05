# 32B 모델 실험 실행 가이드

## 목적
Calculator/Verifier 없이, 32B급 오픈웨이트 단일 모델이 naive 프롬프트와
PoT(Program-of-Thought) 프롬프트 각각에서 어느 정도 성능을 내는지 측정합니다.
(Condition 1: Standard Prompting / Condition 2: PoT — Verifier 없음, 재시도 없음)

## 실행 환경
- Python 3.9+, 필요 패키지는 `requirements.txt` 참고 (openai, pandas, numpy, scipy)
  ```
  pip install -r requirements.txt
  ```
- Ollama 설치 후, 32B급 모델 pull:
  ```
  ollama pull qwen3:32b
  ```
  (실행 전 `ollama show qwen3:32b`로 quantization이 Q4_K_M인지 확인 —
  저희 쪽 실험 전체가 Q4_K_M으로 통일되어 있어 비교의 공정성을 위해 동일 양자화
  필요합니다.)
- `run_poc.py`는 로컬 Ollama의 OpenAI 호환 엔드포인트(`http://localhost:11434/v1`)를
  사용합니다. Ollama가 기본 포트로 떠 있어야 합니다.

## 실행 명령어
```
python run_poc.py --models qwen3:32b --conditions 1 --sample poc_sample_v3.json
python run_poc.py --models qwen3:32b --conditions 2 --sample poc_sample_v3.json
```
두 조건을 한 번에 돌리려면:
```
python run_poc.py --models qwen3:32b --conditions 1 2 --sample poc_sample_v3.json
```

전체 실행 전 소규모 스모크 테스트를 먼저 해보시는 것을 권장드립니다 (`--limit`으로
문항 수 제한):
```
python run_poc.py --models qwen3:32b --conditions 1 2 --sample poc_sample_v3.json --limit 10
```

기타 유용한 옵션:
- `--start` / `--end`: 표본을 나눠서 실행 (중단 후 재개 시)
- `--append`: 이어서 실행할 때 기존 jsonl에 append
- `--tag <이름>`: 출력 파일명에 접미사 추가 (예: `--tag smoke` →
  `poc_qwen3-32b_condition1_smoke.jsonl`)

## 출력
- `results/poc_qwen3-32b_condition1.jsonl`, `results/poc_qwen3-32b_condition2.jsonl`
  (문항별 raw 로그)
- `results/poc_summary.json` (EM 자동 집계)
- `results/audit_sample.jsonl` (Verifier 관련 감사용 — Condition 3을 안 돌리면 거의
  비어 있는 것이 정상입니다)

## 소요 시간 참고
저희 로컬 환경(RTX 4060, 8GB) 기준 8B 모델이 문항당 평균 약 8-50초였습니다.
32B는 이보다 오래 걸릴 수 있어, 전체 실행 전 소규모(20~30문항)로 먼저
테스트해보시는 것을 권장드립니다.

## 파일 구성
- `run_poc.py` — 실험 실행 스크립트 (재시도 피드백 옵션 C, internal_inconsistency
  판정 로직, oracle_judge 검증, mismatch_flagged 정규화 버그 수정 모두 반영된
  최신 버전)
- `PROMPT_SPEC.md` — Calculator/Verifier 및 Condition 1/2 프롬프트 명세
- `poc_sample_v3.json` — 1,000문항 표본 (TAT-QA 기반, seed=7)
- `TAT-QA/tatqa_metric.py`, `TAT-QA/tatqa_utils.py` — TAT-QA 공식 채점 스크립트
  (EM/F1 계산용, MIT License). `run_poc.py`가 이 경로(`TAT-QA/` 하위)를 그대로
  import하므로 폴더 구조를 바꾸지 마세요.
- `requirements.txt`, `.gitignore`

## 문의
실행 중 에러나 궁금한 점 있으시면 언제든 연락 주세요.

## 데이터 출처 및 라이선스

poc_sample_v3.json은 TAT-QA 데이터셋(CC BY 4.0)을 기반으로 필터링·추출한 것입니다.

원 데이터셋: Zhu, F., Lei, W., Huang, Y., Wang, C., Zhang, S., Lv, J.,
Feng, F., & Chua, T.-S. (2021). TAT-QA: A Question Answering Benchmark
on a Hybrid of Tabular and Textual Content in Finance. ACL 2021.
GitHub: https://github.com/NExTplusplus/TAT-QA

`TAT-QA/tatqa_metric.py`, `TAT-QA/tatqa_utils.py`는 위 저장소의 코드를 그대로
가져온 것이며 MIT License가 적용됩니다 (`TAT-QA/LICENSE` 참고).
