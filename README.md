# 한 잔의 서재 — Vercel 연결

이 저장소에는 사이트 코드가 없습니다. 실제 사이트는 Framer에서 공개되어 있고
(https://inclusive-grapefruit-888921.framer.app), `vercel.json`이 모든 주소를
그 Framer 사이트로 연결해 줍니다. 그래서 Vercel 주소로 들어와도 같은 사이트가 보여요.

## 배포 순서

1. GitHub에서 새 저장소를 만듭니다. (예: `hanjan-seojae`, Public/Private 상관없음)
2. 저장소 화면의 **Add file → Upload files**로 `vercel.json`과 `README.md`를 올리고 Commit 합니다.
3. https://vercel.com 에 GitHub 계정으로 로그인합니다.
4. **Add New… → Project** → 방금 만든 저장소의 **Import**를 누릅니다.
5. Framework Preset은 **Other** 그대로 두고, 빌드 설정은 건드리지 않은 채 **Deploy**를 누릅니다.
6. 배포가 끝나면 `https://<프로젝트 이름>.vercel.app` 주소가 생깁니다.

## 알아둘 점

- 사이트를 고칠 때는 Framer에서 수정하고 **Publish**만 하면 됩니다. Vercel은 다시 배포하지 않아도 바뀐 내용이 보여요.
- `vercel.json`을 바꿀 때만 GitHub에 다시 올리면 Vercel이 자동으로 재배포합니다.
- Framer 무료 요금제라면 화면 구석의 Framer 배지가 Vercel 주소에서도 그대로 보입니다.
- 검색엔진용 대표 주소(canonical)는 Framer 주소로 남아 있습니다. 개인 도메인을 쓰려면 Vercel 대신 Framer에 직접 도메인을 연결하는 편이 더 간단해요.
