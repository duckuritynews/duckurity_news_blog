---
slug: rsa-history-principle-pqc
title: "RSA의 역사와 원리, 그리고 PQC"
summary: "49년 동안 인터넷을 지켜 온 RSA는 어떻게 태어나 어떤 원리로 작동할까. 양자내성암호(PQC) 전환 경고가 나온 지금, 확인된 사실과 아닌 것을 짚어 본다."
publishedAt: "2026-12-09T09:00:00+09:00"
draft: false
authors: ["서예솔"]
tags: [RSA, PQC, 양자내성암호, 공개키암호, 소인수분해]
keyPoints:
  - "RSA는 잠그는 키와 여는 키를 나눈 공개키 암호로, 1977년 MIT의 Rivest, Shamir, Adleman이 만들었다."
  - "RSA-2048이 해독됐다는 사실은 확인되지 않았다. RSA-2048의 안전성은 기본적으로 계산상 실행 불가능하다는 데 기인한다."
  - "NIST는 2024년 PQC 표준 3종을 승인했고, 국가정보원은 중요시스템의 전환 목표를 2031년으로 앞당겼다."
---

인터넷에서 로그인을 하거나 물건값을 결제할 때, 화면 뒤에서는 암호가 정보를 지킨다. 그중 오랫동안 대표적으로 쓰여 온 것이 RSA다. RSA는 잠그는 키와 여는 키를 따로 두는 공개키 암호로, 내용을 숨기는 암호화뿐 아니라 상대가 진짜인지 확인하는 전자서명에도 쓰인다.

최근에는 이 RSA의 안전성을 둘러싼 우려가 커졌다. 3일(한국시간) Cloudflare 최고경영자 Matthew Prince가 암호 시스템을 양자내성암호(PQC)로 서둘러 옮기라고 [경고한](https://vibemathlab.com/news/cloudflare-ceo-prince-rsa-elliptic-curve-briefing-2026-12) 것이 계기다. 다만 RSA-2048이 해독됐다는 사실은 [확인되지 않았다](https://www.dailysecu.com/news/articleView.html?idxno=209929). RSA는 어떻게 태어났고, 어떤 원리로 정보를 지켜 왔을까.

## 열쇠를 둘로 나눈 발상: RSA의 역사

![대칭키는 같은 하나의 키로 암호화와 복호화를 하고, 비대칭키는 공개키로 암호화해 개인키로 복호화하는 과정을 비교한 그림](./images/symmetric-asymmetric.png)

1970년대 중반까지 암호의 골칫거리는 열쇠 전달이었다. 잠그는 열쇠와 여는 열쇠가 같으니, 통신하기 전에 열쇠부터 안전하게 건네야 했다. 1976년 Whitfield Diffie와 Martin Hellman은 잠그는 열쇠를 공개해도 되는 [공개키 암호 개념](https://www.wikiwand.com/en/RSA_algorithm)을 내놓았다. 하지만 이를 실현할 적당한 수학 함수는 제시하지 못했다.

답은 MIT에서 나왔다. Ron Rivest, Adi Shamir, Leonard Adleman은 1977년 4월 그 방법을 찾아냈고, 세 사람의 성 앞글자가 [RSA라는 이름](https://www.wikiwand.com/en/RSA_algorithm)이 됐다. 같은 해 8월 과학잡지 사이언티픽 아메리칸의 칼럼을 통해 세상에 알려졌다.

## 소인수분해의 어려움: RSA의 원리

**61 × 53은 구하기 쉽지만, 3233의 인수는 구하기 어렵다.**

61 × 53은 곱셈 한 번이면 3233이 나온다. 반대로 3233만 보고 두 수를 찾으려면 2, 3, 5, 7로 차례차례 나눠봐야 한다. 16번째 소수인 53에 가서야 답이 나온다. 실제 RSA는 십진수로 600자리가 넘는 수(2048비트)를 써서, 지금 알려진 방법으로는 사실상 되돌릴 수 없게 만든다.

RSA는 누구나 볼 수 있는 공개키로 암호화하고, 주인만 가진 개인키로 복호화한다. 먼저 두 소수 p = 61, q = 53을 골라 다음 값을 구한다.

![n과 φ(n) 계산식: n = p × q = 61 × 53 = 3233, φ(n) = (p-1)(q-1) = 60 × 52 = 3120](./images/eq1-n-phi.png)

공개 지수 e는 φ(n)과 서로소인 수로 고른다. 여기서는 e = 17이다. 개인 지수 d는 다음 조건을 만족하는 수로, 2753이 된다.

![e × d ≡ 1 (mod φ(n)), 17 × 2753 ≡ 1 (mod 3120)](./images/eq2-ed.png)

공개키는 (n, e) = (3233, 17), 개인키는 d = 2753이다. 평문 m = 65를 암호화하고 복호화하는 식은 이렇다.

![암호화와 복호화 계산식: c = m^e mod n = 65^17 mod 3233 = 2790, m = c^d mod n = 2790^2753 mod 3233 = 65](./images/eq3-enc-dec.png)

공격자가 3233을 61과 53으로 나눌 수 있으면 φ(n)과 d도 계산할 수 있다.

전자서명은 순서를 뒤집어, 개인키로 서명하고 공개키로 확인한다. 위 예시는 원리만 보여주는 것이며, 실제로는 안전을 위해 [패딩](https://www.wikiwand.com/en/RSA_algorithm)이라는 처리를 더한다.

## 정말 뚫렸나: 확인된 것과 아닌 것

**RSA 해독은 불가능(impossible)이 아니라 계산상 실행 불가능(infeasible)이다.** n의 소인수는 분명히 존재하고, 시간과 자원이 충분하면 언젠가 찾을 수 있다. 다만 2048비트 키는 현재 공개된 방법과 고전 컴퓨터로는 현실적인 시간 안에 풀 수 없다고 본다.

이 어려움은 수학적으로 증명된 것도 아니다. 빠른 인수분해 방법이 아직 알려지지 않았을 뿐이다. 그래서 새 알고리즘이나 대형 양자컴퓨터가 등장하면 infeasible했던 일이 feasible해질 수 있다.

공개적으로 확인된 인수분해 기록은 2048비트에 한참 못 미친다. 2020년에는 829비트(RSA-250)를 푸는 데 약 [2700 코어년](https://www.schneier.com/blog/archives/2020/04/rsa-250_factore.html)이 들었다. 올해 들어 속도가 붙어, 9월에는 AI의 도움을 받은 연구로 [896비트(RSA-896)까지 풀렸다](https://en.wikipedia.org/wiki/RSA_numbers). 비트 수가 늘수록 난이도는 급격히 커지므로, 이 기록이 곧 RSA-2048 해독을 뜻하지는 않는다.

더 오래된 위협은 양자컴퓨터다. 1994년 Peter Shor는 충분히 큰 양자컴퓨터라면 [큰 수를 빠르게 인수분해할 수 있음](https://www.wikiwand.com/en/RSA_algorithm)을 보였다. 다만 그런 규모의 장비는 [아직 존재하지 않는다](https://blog.cloudflare.com/post-quantum-roadmap).

이번 사태가 다른 점은 경고의 출발점이 AI의 수학적 발견이라는 것이다. 암호학자 Filippo Valsorda는 새 공격이 양자가 아닌 [고전 컴퓨터용일 것으로 추정](https://words.filippo.io/nsa-advisory/)했다. 또 NSA가 점검 대상으로 RSA를 지목하지는 않았다고 짚었다. 그의 해석대로라면 Prince의 경고보다 범위가 좁다. 어느 쪽이든 세부 내용이 공개되기 전까지는 추정이다.

## PQC로 가는 길

PQC는 양자컴퓨터로도 풀기 어렵다고 보는 수학 문제를 쓰는 암호다. 특별한 양자 장비 없이 지금의 컴퓨터에서 돌아간다. 미국 국립표준기술연구소(NIST)는 2024년 8월 [첫 표준 3종](https://www.govinfo.gov/content/pkg/FR-2024-08-14/html/2024-17956.htm)을 승인했다.

| 표준 | 알고리즘 | 용도 | 기반 |
| --- | --- | --- | --- |
| FIPS 203 | ML-KEM | 키 교환 | 격자 |
| FIPS 204 | ML-DSA | 전자서명 | 격자 |
| FIPS 205 | SLH-DSA | 전자서명 | 해시 |

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle 8개사는 12월 2일(현지시간) [PQC 전환 공동성명](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)을 발표했다. NIST의 PQC 표준 알고리즘으로 옮기라는 미국 정부 지침을 강하게 지지하고, 전환을 가능한 한 빨리 앞당겨야 한다는 내용이다. 이들은 인터넷 전반에서 이 변화를 이룰 수 있도록 기관과 정부를 지원하겠다고 밝혔다.

국내에서도 도입이 빨라졌다. 국가정보원은 11월 16일 공개한 초안에서 중요시스템의 전환 목표를 [2035년에서 2031년으로](https://byline.network/2026/11/16-746/) 앞당겼다. 확정은 2027년 상반기 예정이다.

새 암호도 영원히 안전하다고 장담할 수는 없다. 11월 말 Anthropic은 격자 문제를 겨냥한 이론적 연구를 내놓았는데, Cloudflare는 [현재의 PQC는 여전히 안전하다](https://www.technology.org/2026/12/01/anthropic-lattice-papers-quantum-algorithm-ml-kem-ml-dsa-cirg-cloudflare/)고 평가했다. 그래서 필요한 것은 어디에 어떤 암호가 쓰이는지 파악하고, 알고리즘을 쉽게 갈아끼울 수 있게 만드는 일이다. 49년 동안 쓰인 RSA가 남긴 과제는 다음 암호도 바꿀 수 있어야 한다는 것이다.

## 참고 자료

- [Cloudflare CEO 발언 시간순 정리 (VibeMathLab)](https://vibemathlab.com/news/cloudflare-ceo-prince-rsa-elliptic-curve-briefing-2026-12)
- [미 정부 공동성명 보도 (The Record)](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)
- [NSA 권고 해설 (Filippo Valsorda)](https://words.filippo.io/nsa-advisory/)
- [Cloudflare PQC 로드맵](https://blog.cloudflare.com/post-quantum-roadmap)
- [RSA 역사와 원리 (Wikiwand)](https://www.wikiwand.com/en/RSA_algorithm)
