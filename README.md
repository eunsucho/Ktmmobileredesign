<a href="https://eunsucho.github.io/Ktmmobileredesign/"><img src="docs/images/plans.webp" alt="슬라이더로 조건을 고르는 요금제 소개 화면" width="100%"></a>

# kt M모바일 가입 여정 리디자인 프로토타입

[프로토타입 열기](https://eunsucho.github.io/Ktmmobileredesign/) (PC 화면 권장)

알뜰폰 가입 과정에서 사람들이 멈추는 지점을 고친 웹 프로토타입이다. 성균관대 경영전략학회 S.ONE과 kt M모바일의 산학협력 프로젝트(2026년 5월)에서 5팀이 제안한 개선 전략을 실제 화면으로 검증하려고 만들었다.

## 화면

<table>
  <tr>
    <td width="33%"><img src="docs/images/compare.webp" alt="지금 쓰는 요금제를 입력해 비교를 시작하는 화면"></td>
    <td width="33%"><img src="docs/images/signup.webp" alt="가입 조건 선택 화면"></td>
    <td width="33%"><img src="docs/images/sim-guide.webp" alt="SIM 활성화 가이드 화면"></td>
  </tr>
  <tr>
    <td valign="top"><b>요금제 비교</b><br>지금 쓰는 요금제를 넣으면 그 기준으로 비교한다.</td>
    <td valign="top"><b>가입 조건 선택</b><br>탐색과 조건 선택을 한 흐름으로 묶었다.</td>
    <td valign="top"><b>SIM 활성화 가이드</b><br>USIM과 eSIM 개통 순서를 단계별로 보여 준다.</td>
  </tr>
</table>

## 왜 만들었나

- **문제:** 20~30대 알뜰폰 이용자 550명 설문과 14명 심층 인터뷰로 가입 단계별 이탈을 쟀다. 최종 이탈률이 84.79%로 업계(72.55%)보다 약 12%p 높았다.
- **방향:** 이탈 원인 가설 8개를 검증하고 개선 전략 8개를 정했다. 요금제 탐색, 비교, 가입 조건 선택, SIM 개통 안내를 고쳤다.
- **검증:** 프로토타입을 배포하고 Microsoft Clarity로 실제 행동을 쟀다. 메인 화면 가입 배너의 클릭률은 20.44%였다.

## 맡은 일

조은수(팀장): 조사 설계와 진행, 프로토타입 구현과 배포, 행동 데이터 측정. 조사와 전략 도출은 5팀이 함께 했다.

## 실행

```bash
npm install
npm run dev
npm run build   # dist/ 에 정적 파일 생성
```

`main`에 올리면 GitHub Actions가 빌드해서 GitHub Pages에 배포한다.

## 파일

| 경로 | 내용 |
| --- | --- |
| `index.html` | 메인 화면 |
| `plan-intro.html`, `plan-intro-renewal.html` | 요금제 소개 |
| `plan-compare.html` | 요금제 비교 |
| `precheck.html` | 가입 조건 선택 |
| `sim-guide.html` | SIM 활성화 가이드 |
| `ktm_mobile_plans.json` | 화면에 쓰는 요금제 데이터 |
| `src/` | 가입 단계 화면 (React) |

3주 안에 검증용으로 만든 것이어서 코드는 정리되어 있지 않다.

## 안내

학생 산학협력 프로젝트의 검증용 화면이며 kt M모바일의 공식 사이트가 아니다. 가입, 결제, 본인인증은 동작하지 않는다. 요금제 정보는 2026년 5월 기준 예시이고 실제와 다를 수 있다. 상표와 로고의 권리는 각 소유자에게 있다. 사용한 외부 자료는 [ATTRIBUTIONS.md](ATTRIBUTIONS.md)에 적었다.
