# dn1-hero-videos

디자인신문(`dn1.kr`) 톱기사 5초 무음 영상 CDN 저장소입니다.
Hero 5-second silent videos for DesignNews (`dn1.kr`), served via jsDelivr.

## 영상 목록 (5~6초 · 무음 · H.264/MP4 · 1280×720 · 24fps)

| 글 ID | 파일 | 크기 | jsDelivr 주소 |
|---|---|---|---|
| 9417 | `dn1-9417-hero-5s.mp4` | 1.31MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9417-hero-5s.mp4` |
| 9535 | `dn1-9535-hero-5s.mp4` | 0.90MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9535-hero-5s.mp4` |
| 9535 v2 | `dn1-9535-hero-v2-5s.mp4` | 1.75MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9535-hero-v2-5s.mp4` |
| 1723 | `dn1-1723-hero-6s.mp4` | 1.68MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-1723-hero-6s.mp4` |
| 9282 | `dn1-9282-hero-5s.mp4` | 1.10MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9282-hero-5s.mp4` |
| 9176 | `dn1-9176-hero-5s.mp4` | 1.29MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9176-hero-5s.mp4` |
| 김정기 전시(대기) | `dn1-kimjunggi-other-eye-5s.mp4` | 1.74MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-kimjunggi-other-eye-5s.mp4` |
| 9641 (대기) | `dn1-9641-hero-5s.mp4` | 1.23MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9641-hero-5s.mp4` |
| 9656 (대기) | `dn1-9656-hanji-crane-5s.mp4` | 1.82MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9656-hanji-crane-5s.mp4` |
| 9882 (대기 · 스위스 3안 수직바 제거) | `dn1-9882-jeongmi-red-sheep-5s.mp4` | 1.87MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9882-jeongmi-red-sheep-5s.mp4` |
| 9963 (대기 · 백사장 v6 · 물음표 9개 → 느낌표 5+4개) | `dn1-9963-omega-2027-5s.mp4` | 1.17MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9963-omega-2027-5s.mp4` |
| 9963 (대기 · 제이미 신작 보정 · AI 마크 제거 → `DesignNews 2027` · 태양 수평선 해무) | `dn1-9963-jamie-final-fixed-5s.mp4` | 1.71MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9963-jamie-final-fixed-5s.mp4` |
| 9963 (최종 · 새 5초 영상 v4 · 제미나이 마크 제거 → `DesignNews 2027` · 해질녘 바다 `2027` 인물 4인) | `dn1-9963-ny2027-v4-5s.mp4` | 1.21MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-9963-ny2027-v4-5s.mp4` |
| 10060 (대기 · K-푸드 숟가락 특집 · 본문 맨 위 5초 영상 · `DesignNews 2027`) | `dn1-10060-kfood-spoon-5s.mp4` | 2.41MB | `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/dn1-10060-kfood-spoon-5s.mp4` |

## 주소 규칙

- jsDelivr CDN: `https://cdn.jsdelivr.net/gh/naviceo56-coder/dn1-hero-videos@main/<파일>`
- GitHub Pages: `https://naviceo56-coder.github.io/dn1-hero-videos/<파일>`

## 참고

- `.nojekyll`: GitHub Pages에서 Jekyll 처리를 건너뛰기 위한 빈 파일입니다.
- `dn1.kr` 홈 톱기사는 이 영상을 1회만 자동 재생(무음) 후 정지하고, 끝나면 `▶ 다시 보기` 버튼을 보여 줍니다. (`loop` 없음)
- 정지 이미지(대표 JPG)는 `dn1.kr`에 그대로 유지하며, 영상이 재생되지 않거나 오류·저전력 환경에서는 대표 JPG가 그대로 보입니다.
- 새 톱기사 영상은 `<글ID>-hero-5s.mp4` 이름으로 이 저장소에 추가하고 `dn1.kr` 스니펫 매핑 배열에 한 줄만 더하면 자동으로 적용됩니다.
