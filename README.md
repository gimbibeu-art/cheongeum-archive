# 청음시 야간시설 기록보관소 · 정적 아카이브

『야간 순찰 기록』 세계관의 **테이프 복구 기록 아카이브** 웹사이트입니다.
빌드 도구 없이 같은 폴더의 파일(`index.html`, `bgm.mp3`, `cam_*.jpg`)만으로 오프라인에서도 동작합니다.

## 폴더 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 사이트 전체 (HTML + CSS + JS 단일 파일). 제목·손글씨 웹폰트 2종(`Chosunilbo_myungjo` · `NostalgicPoliceVibe`)만 `cdn.jsdelivr.net`(눈누)에서 불러오며, 오프라인에서는 시스템 명조·손글씨로 대체됩니다. |
| `cam_a_entry.jpg` · `cam_b_shadow.jpg` · `cam_b_team.jpg` · `cam_a_standoff.jpg` | 시즌 2 파일럿 v3 캠코더 스틸 4컷 (720×1280 JPEG) |
| `bgm.mp3` | 전용 오컬트 앰비언트 배경음 (118초 · 80 kbps stereo · 약 1.2 MB). 헤더의 `🔊 보관실 배경음` 버튼을 눌러야 재생됩니다. |
| `README.md` | 이 안내문 |

## 무료 배포 3줄

1. **GitHub Pages** — 이 폴더를 저장소 루트로 올리고 `Settings → Pages → Deploy from a branch (main / root)` → `https://<계정>.github.io/<저장소>/`
2. **Vercel** — 이 폴더에서 `npx vercel --prod` (또는 GitHub 저장소 연결) → `https://cheongeum-archive.vercel.app`
3. **Netlify** — `app.netlify.com/drop`에 이 폴더를 그대로 끌어다 놓기 → `https://cheongeum-archive.netlify.app`

> 전부 픽션입니다. 실존 인물·기관·사건과 무관합니다.
