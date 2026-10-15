# 권다은 (Daeun Kwon)

국민대학교 정보보안암호수학과 | AWS SAA-C03

---

## Skills

**AI / LLM**  
Claude Code · Kiro(crew) 에이전트 실습 · LLM 기반 자동화

**Cloud (AWS)**  
EC2 · S3 · Lambda · RDS · SQS · SNS · CloudFront · ALB · ECS Fargate · Aurora

**Language**  
Python · C

**Cert**  
AWS Solutions Architect – Associate (2026.06 취득, 유효 ~2029)

---

## Projects

### 주고받고 — 경조사 금전 관계 관리 웹 서비스
Gemini 2.5 Flash로 단체 장부(엑셀·이미지) 자동 파싱. 3주간 v1→v3 반복 개발.  
**내 담당**: 1,000만 DAU 대응 3단계 확장 아키텍처 설계 및 비용 산출 · 외부 사용자 15명 피드백 수집·반영  
`Gemini API` `EC2` `React` `Express` → [github.com/wjins913-code/jugobatgo_v3](https://github.com/wjins913-code/jugobatgo_v3)

### 오늘의 운세 — AI 기반 운세 생성 웹앱
생년월일 입력 → Gemini 또는 Bedrock Nova 선택 → 운세 생성. Lambda·S3·RDS 연동 서버리스 아키텍처.  
`Gemini API` `Bedrock Nova` `Lambda` `S3` `RDS` → [github.com/ekdms3809/aws_cloudcomputing](https://github.com/ekdms3809/aws_cloudcomputing)

### KMU Lost & Found — 국민대 분실물 신고 시스템
EC2 단일 서버(V1) → 관리형 서비스 분리(V2) → 전국 12,246개교·약 800만 명 확장 설계(V3).  
**내 담당**: V3 전국 확장 설계 — Lambda → ECS Fargate 전환, Aurora Serverless v2 + RLS 멀티테넌트, ElastiCache로 DB 읽기 부하 90% 감소 (설계 추정), 피크 30만 동시접속 대응  
`Lambda` `API Gateway` `RDS` `SQS` `ECS Fargate` `Aurora` `ElastiCache` → [github.com/Silbet/kmu-cloud-Lost-n-Found](https://github.com/Silbet/kmu-cloud-Lost-n-Found)

---

ekdms3809@kookmin.ac.kr
