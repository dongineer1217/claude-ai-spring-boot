# 스킬

스킬은 Claude에게 Java 개발의 특정 패턴을 가르치는 재사용 가능한 프롬프트입니다.

## 구조 규칙

각 스킬 폴더에는 다음이 포함됩니다:

| 파일 | 목적 | 대상 |
|------|---------|----------|
| `SKILL.md` | Claude를 위한 지침 | AI (`view`로 로드) 

## 사용 가능한 스킬

### 워크플로우
| 스킬 | 설명 |
|-------|-------------|
| [git-commit](git-commit/) | Java 프로젝트를 위한 컨벤셔널 커밋 메시지 |
| [changelog-generator](changelog-generator/) | git 커밋에서 변경 로그 생성 |
| [issue-triage](issue-triage/) | GitHub 이슈 분류 및 카테고리화 |

### 코드 품질
| 스킬 | 설명 |
|-------|-------------|
| [java-code-review](java-code-review/) | 체계적인 Java 코드 리뷰 체크리스트 |
| [api-contract-review](api-contract-review/) | REST API 감사: HTTP 의미론, 버전 관리, 호환성 |
| [concurrency-review](concurrency-review/) | 스레드 안전성, 경쟁 조건, @Async, Virtual Threads |
| [performance-smell-detection](performance-smell-detection/) | 코드 수준 성능 스멜 (스트림, 박싱, 정규식) |
| [test-quality](test-quality/) | JUnit 5 + AssertJ 테스팅 패턴 |
| [maven-dependency-audit](maven-dependency-audit/) | 업데이트 및 취약점을 위한 의존성 감사 |
| [security-audit](security-audit/) | OWASP Top 10, 입력 유효성 검사, 인젝션 방지 |

### 아키텍처 & 설계
| 스킬 | 설명 |
|-------|-------------|
| [architecture-review](architecture-review/) | 매크로 수준 검토: 패키지, 모듈, 레이어, 경계 |
| [solid-principles](solid-principles/) | Java 예시를 갖춘 S.O.L.I.D. 원칙 |
| [design-patterns](design-patterns/) | Factory, Builder, Strategy, Observer, Decorator 등 |
| [clean-code](clean-code/) | DRY, KISS, YAGNI, 명명, 리팩토링 |

### 프레임워크 & 데이터
| 스킬 | 설명 |
|-------|-------------|
| [spring-boot-patterns](spring-boot-patterns/) | Spring Boot 모범 사례 |
| [java-migration](java-migration/) | Java 버전 업그레이드 가이드 (8→11→17→21) |
| [jpa-patterns](jpa-patterns/) | JPA/Hibernate 패턴 (N+1, 지연 로딩, 트랜잭션) |
| [logging-patterns](logging-patterns/) | 구조화 로깅 (JSON), SLF4J, MDC, AI 친화적 포맷 |

## 새 스킬 추가하기

### 시작 전

기존 스킬과 비교하여 스킬 아이디어를 검증하세요:

- [ ] **중요한 중복 없음** - 유사한 스킬이 있는지 위 표 확인
- [ ] **명확한 수준** - Micro (함수) / Meso (클래스) / Macro (패키지) / Framework / Cross-cutting
- [ ] **명확한 유형** - Audit (기존 코드 검토) 또는 Template (작성 방법 제시)
- [ ] **고유한 가치** - 기존에 없는 무엇을 추가하는가?
- [ ] **집중된 범위** - 한 세션에서 적용 가능 (<15개 체크리스트 항목)

> 📖 **전체 가이드라인:** [docs/SKILL_GUIDELINES.md](../../docs/SKILL_GUIDELINES.md)

### 구현 단계

1. 폴더 생성: `.claude/skills/<skill-name>/`
2. Claude를 위한 지침이 담긴 `SKILL.md` 생성
3. 사람을 위한 문서가 담긴 `README.md` 생성 (기존 README를 템플릿으로 사용)
4. 이 표 업데이트
5. 메인 README.md 업데이트

## 사용법

스킬은 컨텍스트에 따라 Claude Code가 자동으로 로드합니다. 직접 호출할 수도 있습니다:

```bash
# 자동 - Claude가 스킬을 언제 사용할지 감지
> "Commit these changes"        # git-commit 로드
> "Review this code for SOLID"  # solid-principles 로드

# 수동 - 슬래시 커맨드로 호출
> /git-commit
> /solid-principles
```

## 더 알아보기

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) - 스킬 생성 및 사용에 관한 공식 가이드
