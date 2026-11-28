# 운영 이미지 CVE 검사와 메일 알림

`main`이 운영 기준이다. 매일 한국 시각 05시 29분에 `Scan running OCI image`가 SSH로 `jandi-band`의 실제 registry digest를 확인하고 `linux/amd64` 이미지를 검사한다. 같은 서버의 Nginx 운영 digest도 검사한다.

Trivy는 수정 버전 제공 여부와 관계없이 모든 심각도의 CVE를 JSON 아티팩트에 기록한다. 발견 건수가 한 건 이상이면 검사 실행을 실패로 표시한다. GitHub Actions의 실패 메일에서 해당 실행과 보고서를 확인할 수 있다. 운영 이미지 조회 또는 검사 자체가 실패한 경우에도 해당 단계가 실패로 표시된다.

검사에는 패키지 수정, PR 생성·병합 및 운영 배포 단계가 없다. 보안 수정 PR 자동 생성은 저장소 설정에서 끈다. 일반 버전 업데이트 PR은 기존 분기별 일정을 따른다. 패치와 게이트웨이 변경은 운영자가 검토하고 Actions에서 직접 배포한다. 앱 CI는 후보 이미지의 수정 가능한 HIGH·CRITICAL 취약점을 계속 검사한다.

## 이 서버의 Nginx

`gateway/compose.yaml`은 이 서버에 적용할 이미지 참조를 담는다. 라우팅, 인증서, 볼륨, 리소스 설정은 호스트의 `/opt/gateway/compose.gateway.yaml`에서 관리한다. `Roll out host Nginx`는 앱 배포 잠금을 획득하고 `nginx -t`를 거친 뒤 이미지를 교체한다. 원본 서버의 TLS 인증서와 HTTP 200을 확인하며 실패하면 실제 직전 digest를 복구한다.

Python 서버, Spring 서버, ARM 서버 순서로 진행한다. 뒤의 서버는 앞 서버의 공개 GitHub Actions 실행에서 같은 digest의 성공 기록을 확인한다. 각 저장소의 `production` 환경과 SSH 키는 자기 서버에서만 사용한다. 배포하려면 Actions의 `Roll out host Nginx`에서 `main`을 선택해 직접 실행한다.
