---
slug: guardduty-rds-data-activity
title: "정상적으로 로그인한 해커를 찾아내는 방법"
summary: "Amazon GuardDuty가 데이터베이스의 평소 사용 패턴을 학습해 데이터 유출과 파괴 징후를 찾는 원리와 한계를 쇼핑몰 주문 조회 사례로 살펴본다."
publishedAt: "2026-12-29T09:00:00+09:00"
draft: false
authors: ["최상훈"]
tags: ["AWS", "Amazon GuardDuty", "RDS", "PostgreSQL", "이상행위 탐지", "데이터 유출"]
keyPoints:
  - "공격자는 탈취한 계정의 접근 권한을 이용해 데이터베이스에 저장된 정보를 수집할 수 있다."
  - "AWS는 머신러닝으로 데이터베이스의 평소 사용 패턴을 학습해 비정상적인 데이터 조회와 삭제를 탐지하는 기능을 공개했다."
  - "GuardDuty는 데이터베이스 계정의 활동 패턴을 분석하고, 보안 담당자는 탐지된 활동을 실제 업무 기록과 대조해 침해 여부를 조사한다."
---

![탈취한 고객센터 직원 계정으로 쇼핑몰 주문 관리 화면에 로그인한 공격자](./images/employee-account-login.png)

## 정상적인 계정으로 접근하는 공격자

쇼핑몰에서 고객이 배송 현황을 문의하면 고객센터 직원은 주문 내역을 조회해 상품의 출고 여부를 확인한다. 이 과정에서 직원은 수령인의 이름과 연락처, 배송지 등 업무에 필요한 개인정보를 열람한다.

역할 기반 접근 제어를 적용한 기업은 이러한 개인정보를 보호하기 위해 담당 업무에 따라 직원의 데이터 접근 권한을 나눈다. 고객센터 직원에게는 주문 정보를 조회할 권한을 부여하고, 상품 등록을 담당하는 직원에게는 상품 정보를 등록하고 수정할 권한을 부여하는 식이다.

공격자가 피싱이나 악성코드로 탈취한 인증정보로 고객센터 직원의 계정으로 로그인하면 그 계정에 허용된 범위에서 고객정보를 열람할 수 있다. 공격자가 직원과 같은 주문 조회 기능을 이용하면 데이터베이스에는 정상적인 고객 상담 때와 유사한 요청이 전달될 수 있다.

두 활동을 구분할 단서 중 하나가 조회량이다. 고객센터 직원은 주로 문의를 접수한 고객의 주문 내역을 확인한다. 이 계정으로 기간별 검색도 할 수 있다면 공격자는 여러 고객의 주문 내역을 한꺼번에 조회할 수 있다. 평소와 비교해 조회량이 얼마나 달라졌는지 살펴보면 계정이 악용된 흔적을 찾는 데 도움이 된다.

## 로그인 이후의 활동까지 분석하는 AWS

2026년 10월 8일 아마존웹서비스(AWS)는 데이터베이스의 사용 패턴을 분석해 데이터 유출과 파괴 징후를 탐지하는 기능을 공개했다. AWS 환경에서 보안 위협을 탐지하는 서비스인 Amazon GuardDuty의 데이터베이스 보호 기능을 확장한 것이다.

기존 RDS Protection은 데이터베이스 로그인 기록을 분석해 비정상적인 접근 시도를 탐지했다. 여기서 로그인은 사용자나 애플리케이션이 데이터베이스에 접속할 때 거치는 인증을 뜻한다. 가령 비정상적인 로그인 실패가 여러 차례 이어진 뒤 공인 IP 주소에서 이례적인 로그인 성공이 관측되면 GuardDuty는 무차별 대입 공격이 성공했을 가능성을 알린다. 보안 담당자는 해당 접속이 정상적인 업무 과정에서 발생했는지 조사한다.

공격자가 이미 인증정보를 확보한 상태라면 첫 시도에 로그인할 수도 있다. 이때는 접속 이후의 활동이 중요한 단서가 된다. AWS가 추가한 데이터 활동 분석 기능(RDS Protection for data activity)은 데이터베이스 계정이 어떤 작업을 수행하고 얼마나 많은 데이터를 조회하거나 삭제했는지 분석한다. 이 기능은 Amazon Aurora PostgreSQL과 Amazon RDS for PostgreSQL의 지원 버전에서 이용할 수 있다.

![두 서류 더미 사이에서 주문 기록과 그래프를 살펴보며 평소 사용 패턴을 학습하는 GuardDuty 로봇](./images/guardduty-pattern-learning.png)

## 쿼리를 분석해 평소 사용 패턴을 학습한다

고객 관리 프로그램은 데이터베이스에 작업을 요청할 때 SQL이라는 언어를 사용한다. SQL 문으로 데이터를 조회·추가·수정·삭제할 수 있다. 이 중 데이터를 조회할 때 사용하는 대표적인 명령이 `SELECT`다.

가령 고객센터 직원이 주문번호를 입력하고 조회 버튼을 누르면 프로그램이 해당 번호를 조건으로 `SELECT` 쿼리를 실행한다고 가정해 보자. 데이터베이스는 조건과 일치하는 주문 정보를 프로그램에 반환하고, 직원은 화면에 표시된 정보를 확인한다.

조회 조건을 주문번호에서 주문 기간으로 바꾸면 그 기간에 접수된 여러 주문을 한꺼번에 가져올 수 있다. 두 조건을 각각 하나의 `SELECT` 문으로 조회해도 결과로 돌아오는 행 수는 크게 달라진다. 주문 한 건이 결과 한 행에 해당한다면 특정 주문번호로 검색할 때는 한 행을, 주문 1천 건이 접수된 기간을 검색할 때는 1천 행을 가져오는 식이다.

GuardDuty는 `SELECT` 문을 실행한 횟수와 그 결과로 반환된 행 수를 별개의 지표로 기록한다. 머신러닝 모델은 실행된 쿼리와 데이터 접근량, 작업을 수행한 데이터베이스 계정과 접속 환경 등을 분석해 평소 사용 패턴을 학습한다.

이렇게 형성한 정상적인 활동의 기준을 베이스라인(Baseline)이라고 한다. GuardDuty는 새롭게 관측한 활동을 베이스라인과 비교해 평소보다 조회량이 급격하게 증가했는지, 이러한 변화가 처음 관측된 IP 주소나 사용자와 관련이 있는지 살펴본다.

![왼쪽부터 대량 조회는 붉은 레이저가 데이터 벽을 훑는 모습으로, 대량 삭제는 여러 줄이 검게 변한 모습으로, 테이블 제거는 벽이 무너진 모습으로 표현한 그림](./images/database-activity-detection.png)

## 데이터 유출과 파괴 행위를 탐지한다

GuardDuty가 탐지하는 주요 이상행위는 평소보다 많은 데이터가 조회되는 경우, 대량의 데이터가 삭제되는 경우, 테이블 제거와 같은 파괴적 작업이 발생하는 경우로 나눌 수 있다.

**첫 번째는 평소보다 많은 데이터를 조회하는 행위다.** 공격자는 개인정보나 기업 기밀을 수집하기 위해 여러 건의 데이터를 한꺼번에 조회하기도 한다. GuardDuty는 이 과정에서 나타나는 조회량과 접속 환경의 변화를 분석해 정보 유출 징후를 찾는다.

가령 쇼핑몰의 고객센터용 데이터베이스 계정이 하루에 조회하는 주문 내역이 평소 100건에서 9만 건으로 늘었다고 가정해 보자. 앞서 살펴본 것처럼 주문 한 건을 한 행으로 반환한다면 이날 반환된 행 수는 평소의 900배다. 보안 담당자는 해당 계정이 어떤 주문 정보에 접근했는지 확인해 개인정보 대량 수집 여부를 조사할 수 있다.

**두 번째는 데이터를 대량으로 삭제하는 행위다.** SQL의 `DELETE` 명령어는 테이블에서 특정 조건에 해당하는 행을 삭제하는 데 사용한다. 예를 들어 PostgreSQL에서 배송 상태가 ‘출고 대기’인 주문만 삭제하려면 주문 테이블의 `DELETE` 권한과 배송 상태 열을 읽을 수 있는 `SELECT` 권한이 모두 필요하다. GuardDuty는 `DELETE` 실행 횟수와 실제로 삭제된 행 수를 분석해 비정상적인 삭제 작업을 탐지한다.

공격자가 이 두 권한을 가진 계정을 탈취해 배송을 앞둔 주문 내역을 대량으로 지우면 판매자는 어떤 상품을 누구에게 배송해야 하는지 확인하기 어려워진다.

**세 번째는 테이블을 제거하거나 비우는 작업이 평소보다 잦아지는 경우다.** PostgreSQL은 주문 정보를 행과 열로 구성된 테이블에 저장한다. `TRUNCATE`는 테이블을 남겨 두고 데이터를 비우며, `DROP TABLE`은 테이블 자체를 제거한다. GuardDuty는 이러한 명령의 실행 횟수와 대상 객체, 접속 정보 등을 분석한다.

공격자가 테이블을 제거할 권한을 확보해 주문 테이블을 삭제하면 그 테이블에 의존하는 기존 주문 조회와 신규 주문 등록 기능이 모두 중단될 수 있다.

이와 함께 GuardDuty는 위협 인텔리전스를 활용해 알려진 악성 IP 주소나 Tor 출구 노드의 IP 주소에서 데이터 유출이 의심되는 쿼리 또는 파괴적 명령이 실행되는지도 확인한다.

## 데이터베이스 계정마다 다른 사용 패턴을 반영한다

머신러닝 기반 이상행위 탐지의 특징은 데이터베이스와 계정별로 평소 사용 패턴의 차이를 반영한다는 점이다. 고객의 문의를 처리할 때와 판매 대금을 정산할 때 필요한 주문 정보의 양이 다르기 때문이다.

여기서 데이터베이스에 접속하는 계정과 직원이 업무 프로그램에 로그인할 때 사용하는 계정을 구분해야 한다. 여러 직원이 서로 다른 아이디로 고객 관리 프로그램에 로그인하더라도 프로그램은 하나의 계정으로 데이터베이스에 접속할 수 있다. 이 경우 개별 직원의 활동을 확인하려면 프로그램의 이용 기록을 함께 살펴봐야 한다.

쇼핑몰의 고객센터와 정산 프로그램이 각각 별도의 데이터베이스 계정을 사용한다고 가정해 보자. 고객센터 프로그램은 문의가 접수된 고객의 주문 내역을 조회하고, 정산 프로그램은 판매자에게 지급할 금액을 계산하기 위해 일정 기간에 접수된 주문 내역을 건별로 가져온다. 이 경우 정산 프로그램이 평소 데이터베이스에서 가져오는 행 수가 더 많다.

정산 방식에 따라서도 반환되는 행 수가 달라진다. 데이터베이스에서 주문 금액을 모두 더한 뒤 합계만 프로그램에 전달한다면 주문 6만 건을 처리해도 결과는 한 행일 수 있다. 아래 예시에서는 두 프로그램 모두 주문 한 건당 한 행을 가져오는 것으로 가정했다.

**모든 계정에 동일한 경보 기준을 적용하면 어떤 차이가 생길까?**

| 데이터베이스 계정 | 평소 하루 반환 행 수 | 당일 반환 행 수 | 10만 행 이상일 때 경보 | 5만 행 이상일 때 경보 |
|---|---:|---:|---|---|
| 고객센터 | 100행 | 90,000행 | 미발생 | 발생 |
| 정산 | 60,000행 | 60,000행 | 미발생 | 발생 |

*단일 경보 기준의 영향을 설명하기 위한 가상 사례다. 하루 단위의 집계 기간과 두 경보 기준은 예시를 위해 설정했다.*

하루에 10만 행 이상을 조회하면 경보가 발생하도록 설정한 경우 고객센터 계정의 조회량은 평소의 900배에 달하지만 경보가 발생하지 않는다. 기준을 5만 행으로 낮추면 이날 두 계정 모두 경보 조건을 충족한다. 정산 계정은 평소와 똑같이 6만 행을 조회했다.

이러한 문제를 줄이는 방법은 계정별로 업무량에 맞는 기준을 설정하는 것이다. 다만 계정마다 규칙을 직접 관리하면 계정이 늘어날 때마다 검토할 기준이 늘고, 업무가 달라질 때는 기존 설정을 조정해야 한다.

머신러닝을 활용하면 평소 활동의 기준을 형성하는 과정을 자동화할 수 있다. 각 계정에서 관측한 조회량이 기존 패턴에서 얼마나 벗어났는지 분석하면 정산 계정의 일상적인 대량 조회와 고객센터 계정의 이례적인 대량 조회를 구분할 단서를 얻을 수 있다.

## 머신러닝 기반 이상행위 탐지의 한계

머신러닝 기반 이상행위 탐지는 평소 활동과의 차이를 이용하기 때문에 학습에 필요한 시간과 업무 환경의 변화, 공격자의 행동 방식에 영향을 받는다.

**첫 번째는 정상적인 사용 패턴을 학습하는 데 시간이 필요하다는 점이다.** 가령 매주 금요일마다 대규모 정산 작업을 수행하는 계정이 있다면 월요일부터 목요일까지 수집한 활동 정보만으로는 금요일의 업무 특성을 파악하기 어렵다.

AWS에 따르면 데이터 활동 분석 기능을 처음 활성화하거나 새로운 데이터베이스 인스턴스를 생성할 경우 정상적인 사용 패턴을 학습하는 데 최대 2주가 소요된다. 이 기간에는 해당 데이터 활동의 이상 징후에 관한 탐지 결과가 생성되지 않을 수 있다.

**두 번째는 업무 환경의 변화로 정상적인 활동을 공격으로 판단하는 오탐이 발생할 수 있다는 점이다.** 평소와 다른 업무를 수행하는 과정에서 기존에 학습한 사용 패턴을 벗어나는 경우가 있기 때문이다.

예를 들어 물류센터에서 사고가 발생해 쇼핑몰이 배송 지연 대상 고객에게 안내 문자를 보내기로 했다고 하자. 고객센터에서 안내 대상자를 확인하기 위해 해당 물류센터의 주문 내역을 한꺼번에 조회하면 평소보다 조회량이 급격히 증가해 이상행위로 탐지될 수 있다.

**세 번째는 정상 업무와 유사한 활동을 쿼리 패턴만으로 구분하기 어렵다는 점이다.** 내부자의 개인정보 오남용이 한 예다. 직원이 고객 상담을 위해 정상적으로 조회한 개인정보를 나중에 사적인 목적으로 사용하더라도 처음의 조회 기록은 그대로 남는다. 이때는 조회 이후 해당 정보가 어디에 저장되고 전달되었는지 살펴봐야 한다.

따라서 보안 담당자는 탐지 결과를 실제 업무 내용과 대조해야 한다. 앞서 고객센터 계정이 하루에 주문 9만 건을 조회한 사례라면 그날 배송 지연 안내 업무가 있었는지 확인하고, 기록에 남은 조회 조건과 실제 안내 대상 범위를 비교하는 것이다.

GuardDuty는 탐지 결과를 제공하지만 분석에 사용한 원본 데이터 활동 로그는 사용자에게 직접 제공하지 않는다. 이러한 조사에 대비하려면 데이터베이스 감사 로그와 애플리케이션 이용 기록, 네트워크 통신 기록을 별도로 수집해 관리해야 한다.

고객 관리 프로그램의 이용 기록과 데이터베이스 감사 로그를 대조하려면 프로그램의 요청 식별자와 해당 요청으로 실행된 데이터베이스 작업을 연결해 기록해야 한다. 예를 들어 PostgreSQL 감사 도구인 pgAudit의 문장 식별자(`STATEMENT_ID`)는 데이터베이스 세션 안에서만 유효한 번호다. 이 번호를 세션 정보 및 프로그램의 요청 식별자와 함께 기록해 두면 보안 담당자는 어떤 계정의 요청으로 주문 정보가 조회됐는지 추적할 수 있다.

이어서 보안 담당자는 네트워크 통신 기록에서 외부 전송 시각과 목적지, 전송량을 확인한다. 실제로 어떤 주문 정보가 외부로 전달됐는지 밝히려면 파일 내보내기 기록 등 전송 대상과 내용을 확인할 수 있는 증거를 함께 살펴봐야 한다.

---

## 출처

1. [NIST CSRC, Role-Based Access Control — Definitions](https://csrc.nist.gov/glossary/term/role_based_access_control)
2. [MITRE ATT&CK, Valid Accounts (T1078)](https://attack.mitre.org/techniques/T1078/)
3. [AWS, Amazon GuardDuty RDS Protection 데이터 유출 및 파괴 탐지 기능 발표, 2026년 10월 8일](https://aws.amazon.com/ko/about-aws/whats-new/2026/10/guardduty-rds-data-exfiltration/)
4. [Mandiant, UNC5537 Targets Snowflake Customer Instances for Data Theft and Extortion — Campaign Overview](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion)
5. [AWS, GuardDuty RDS Protection finding types](https://docs.aws.amazon.com/guardduty/latest/ug/findings-rds-protection.html)
6. [AWS, GuardDuty RDS Protection — Supported databases 및 RDS data activity](https://docs.aws.amazon.com/guardduty/latest/ug/rds-protection.html)
7. [PostgreSQL, The SQL Language — Querying a Table](https://www.postgresql.org/docs/current/tutorial-select.html)
8. [PostgreSQL, Data Manipulation](https://www.postgresql.org/docs/current/dml.html)
9. [AWS, Finding details — RDS data activity-based anomalies](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings-summary.html)
10. [PostgreSQL, DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
11. [PostgreSQL, DROP TABLE — Description](https://www.postgresql.org/docs/current/sql-droptable.html)
12. [AWS Database Blog, Multi-tenant data isolation with PostgreSQL Row Level Security — Alternative approach](https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/)
13. [PostgreSQL, Aggregate Functions](https://www.postgresql.org/docs/current/tutorial-agg.html)
14. [NIST SP 800-94, Guide to Intrusion Detection and Prevention Systems, §2.3.2 및 §3.2.3](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-94.pdf#page=19)
15. [AWS, Remediating a potentially compromised database — Anomalous exfiltration activity](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty-remediate-compromised-database-rds.html)
16. [ASD·CISA 등, Best practices for event logging and threat detection, 7~9쪽](https://www.cyber.gov.au/sites/default/files/2024-08/best-practices-for-event-logging-and-threat-detection.pdf#page=8)
17. [AWS, Using pgAudit to log database activity](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.pgaudit.html)
18. [OWASP, Logging Cheat Sheet — Event attributes 및 Which events to log](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
19. [AWS, Flow log records — srcaddr, dstaddr, bytes](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html)
20. [pgAudit, PostgreSQL Audit Extension — Format, STATEMENT_ID](https://github.com/pgaudit/pgaudit#format)
