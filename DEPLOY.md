# 운동장 종합관리 V13.17.1 — GitHub Pages 배포 정보

- **배포 주소**: https://sungtae2216.github.io/field-manager-v13/
- **저장소**: https://github.com/sungtae2216/field-manager-v13 (public, `main`)
- **최초 배포 커밋**: `9ecb98d` "운동장 종합관리 V13.0 PWA 배포"
- **V13.0.1 수정 배포**: `71c90cb` (캐시 `field-manager-v13-v2`)
- **V13.1 배포**: 캐시 `field-manager-v13-v3`
- **V13.1.1 배포**: 캐시 `field-manager-v13-v4` (자재층 설정 접힘·탭 첫 화면 수정, 설정의 `새 버전 확인·적용`)
- **V13.2 배포**: 캐시 `field-manager-v13-v5` (작업일지 실시간 연동, 근무일수 달력·일당/3.3%/4대보험 정산)
- **V13.3 배포**: 캐시 `field-manager-v13-v6` (⑧ 입체면도 3D·4방향 단면도 분리, ④ 사이드 배수로 기준 −/+·인셋)
- **V13.5~V13.7 배포**: 캐시 `field-manager-v13-v7`~`v10` (⑧ 정밀·물길·달력·일지)
- **V13.7.1 배포**: 캐시 `field-manager-v13-v11` (⑧ 물 흐름 화살표 방향 = 실제 설계면 −∇Z의 3D 투영·8×8 파란 화살표·평탄/물고임 정리)
- **V13.9 배포**: 캐시 `field-manager-v13-v14`
- **V13.10 배포**: 캐시 `field-manager-v13-v15` (⑥ 화면 순서·상세 접힘, ② 3개 메인 카드, 배수판 접점 고정 곡선, 스태프 자동 변환)
- **V13.12 배포**: 캐시 `field-manager-v13-v17` (배수판 실측 높이·공통 설계면·시공 단계별 보기)
- **V13.13 배포**: 캐시 `field-manager-v13-v18` (계산기 상단 바 삭제, 아이폰 상태바 겹침, ⑥ 상단 복원, 0레벨 기준점, ④ 단면도 좌우 배수판 높이)
- **V13.7.2 배포**: 캐시 `field-manager-v13-v12` (근무일수 기록 삭제·자동 연동 제외/복원·휴무 구분·미래(예정) 구분·정산 실시간 재계산)
- **V13.15.1 배포**: 캐시 `field-manager-v13-v21` (④ 사이드 높이 = 배수판 상단 + 사이드, ⑧ 입체면도 지형·물길 캐시·프레임 묶음)
- **V13.16 배포**: 캐시 `field-manager-v13-v22` (주소 즉시 좌표·저장 막힘 해제, 성토 기준 물량, ⑧ 4방향/3D 통일)
- **V13.16.1 배포**: 캐시 `field-manager-v13-v23` (주소→좌표 핫픽스 — 시·도 약칭 주소(충북→충청북도)·예전 좌표 삭제)
- **V13.17 배포**: 캐시 `field-manager-v13-v24` (⑧ 높이 기준 [배수판]/[센터] · 기준 배수판 0전 · 0전 교차점 · 4방향 평탄 구간 제거 · 시설물 표시)
- **V13.17.1 배포**: 캐시 `field-manager-v13-v25` (속도 개선 — 화면 한 번에 같은 계산 100만 회 반복 제거, 탭 전환 6~20배·입력 3배 빨라짐)
- **V13.50 배포**: 캐시 `field-manager-v13-v60` (달력 ↔ 작업일지·메모 현장 자동 연동 · 그 날짜 현장 칩 · 저장/삭제 즉시 달력·근무일수 반영 · 날짜 요약 '일한 일수')
- **V13.49 배포**: 캐시 `field-manager-v13-v59` (⑧ 성토 보기 = ⑥ 맨바닥 실측면 · 골재 = 맨바닥+골재 · 옆면 측면 벽 불투명 · 날씨 캐시 정리 오류 수정)
- **Pages 설정**: Deploy from a branch / `main` / `/ (root)` (legacy build), `.nojekyll` 포함

## 올린 파일 (배포 원본 = `work/field-v13/site/`)
| 파일 | 설명 |
|---|---|
| index.html | 단일 HTML 앱 (외부 CDN 없음) |
| manifest.webmanifest | `start_url: ./index.html`, `scope: ./`, 아이콘 상대경로 → 서브경로 배포 호환 |
| sw.js | `register('sw.js')` 상대 등록, 캐시 이름 `field-manager-v13-v25` (V13.17.1) |
| icon-192.png / icon-512.png | PWA 아이콘(maskable 포함) |
| .nojekyll | GitHub Pages Jekyll 처리 끄기 |

## 수정해서 다시 올릴 때
```bash
cd work/field-v13/pwa           # 원본 수정
cp index.html manifest.webmanifest sw.js icon-192.png icon-512.png ../site/
cd ../site && git add -A && git commit -m "..." && git push
```
- **sw.js의 `CACHE` 값을 v4, v5, v6 …로 올려야** 이미 설치된 기기에서 새 버전이 반영됩니다(안 올리면 기존 캐시가 계속 쓰임).
- Pages 반영은 푸시 후 1~2분.

## 검증 방법 (실주소)
```bash
cd work/field-v13/test
LD_LIBRARY_PATH=/workspace/vendor/sysroot/usr/lib/x86_64-linux-gnu \
TMPDIR=/workspace/tmp/pwdl \
python3 verify_deploy.py https://sungtae2216.github.io/field-manager-v13/
```
- `verify_deploy.py`: 자산 200 / 콘솔·페이지 오류 0 / 메인 렌더 / SW 등록·캐시 / 오프라인 재로딩
- `verify_offline_flow.py`: 오프라인에서 현장 등록→계산기→재로딩 후 데이터 유지

> 이 컨테이너에는 시스템 Chromium이 없고 `/tmp`가 128MB라 Playwright 기본 설치가 실패한다.
> `TMPDIR`을 workspace로 돌리고(`python3 -m playwright install chromium`), Debian 라이브러리는
> `dpkg-deb -x`로 `vendor/sysroot`에 풀어 `LD_LIBRARY_PATH`로 붙여서 사용한다.

## 설치(사용자)
- 아이폰 Safari: 주소 열기 → 공유 → **홈 화면에 추가**
- 갤럭시: Chrome/삼성인터넷 → 앱 설치
- PC: Chrome/Edge 주소창의 설치 아이콘
- 설치 후 한 번은 온라인으로 실행해 캐시를 받아 두어야 오프라인에서 열립니다.
