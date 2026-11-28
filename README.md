# KoreaEPG

[epg2xml](https://github.com/epg2xml/epg2xml)을 GitHub Actions에서 주기적으로 실행해 한국 TV 편성표(XMLTV)를 GitHub Pages로 배포합니다. Plex, Jellyfin, TVHeadend 등에 XMLTV 소스로 넣어 쓰면 됩니다.

## XML URL

```
https://pythonkor.github.io/KoreaEPG/xmltv.xml
```

## 갱신 시각

매일 한국시간 **03:00**, **15:00** (UTC 18:00, 06:00). 수집 범위는 2일치(`FETCH_LIMIT: 2`)입니다.

## 수록 채널

NAVER에서 제공하는 TV 채널 전부(310개)를 수집합니다.

- 지상파 45개(지역 KBS·MBC·민방 포함), 종합편성 4개, 케이블 249개, 해외위성 4개, 스카이라이프 전용 8개
- 스카이라이프 카테고리에 같은 채널이 다른 ID로 중복된 경우와 라디오는 제외했습니다.
- NAVER에 편성 정보가 없는 채널(예: 디즈니채널)은 실행 시 자동으로 건너뜁니다.
- 전체 수집에 약 10분이 걸리고, XML 크기는 6~7MB입니다.

## 채널 추가·변경

1. 로컬에서 epg2xml을 설치하고 채널 목록 캐시를 만듭니다.
   ```bash
   pip install "epg2xml[all] @ git+https://github.com/epg2xml/epg2xml.git"
   epg2xml run --config epg2xml.json --channelfile Channel.json --xmlfile xmltv.xml
   ```
2. `Channel.json`에서 원하는 채널의 제공자와 `ServiceId`를 찾습니다. 이 파일은 캐시이므로 편집하거나 커밋하지 않습니다.
3. `epg2xml.json`의 해당 제공자 `MY_CHANNELS`에 `{"ServiceId": "..."}`를 추가합니다. 꺼져 있는 제공자라면 `"ENABLED": true`로 바꿉니다.
4. 로컬에서 실행해 결과를 확인한 뒤 커밋·푸시합니다. 다음 스케줄부터 반영되고, 바로 반영하려면 수동 실행합니다.

## 수동 실행

- 웹: 저장소의 **Actions** 탭 → **Build EPG** → **Run workflow**
- CLI: `gh workflow run "Build EPG"`

## 운영 메모

- 스케줄 실행은 GitHub 부하에 따라 지연될 수 있습니다.
- 공개 저장소는 60일간 활동이 없으면 스케줄이 자동 비활성화됩니다. 알림이 오면 Actions 탭에서 다시 켜세요.
- 스크래핑이 전부 실패하면(`<programme>` 0개) 배포를 중단하므로 기존 XML이 그대로 유지됩니다.
- 해외 IP 차단으로 실패하는 제공자가 있으면 `KR_PROXY` 시크릿에 국내 프록시를 등록할 수 있습니다(`gh secret set KR_PROXY`). 프록시 정보는 파일에 기록하지 마세요.

## 라이선스

편성표 생성은 [epg2xml](https://github.com/epg2xml/epg2xml)을 수정 없이 사용합니다. epg2xml은 BSD-3-Clause 라이선스를 따릅니다.
