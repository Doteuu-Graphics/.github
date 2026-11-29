<div align="center">

# dot.

**Everything starts with a dot.**

마인크래프트 서버를 띄우고, 배포하고, 플레이어의 게임까지 맞춰 주는 가벼운 도구들.
<br>
Lightweight tools to run Minecraft servers, ship their setup, and keep every player in sync.

</div>

---

## 👋 Doteuu

**Doteuu**(발음: **도트**)는 **dot.** 제품군을 만드는 개발 브랜드입니다.
서버를 운영하는 사람과 그 서버에서 노는 사람 모두 설정과 설치에 시간을 덜 쓰고 게임에 더 집중하게 하는 것이 목표입니다.

## 🧩 dot. 제품군

| 제품 | 누구를 위해 | 하는 일 | 상태 |
| --- | --- | --- | --- |
| **[Dot Server Engine](https://github.com/Doteuu-Graphics/Doteuu_ServerEngine)**<br>도트 서버 엔진 | 서버 관리자 | 서버 설치·구동·관리·모니터링·백업·복원을 한 곳에서. 공식 서버를 받아 바로 띄우고, 다른 기기의 브라우저에서도 같은 화면으로 관리 | 개발 중<br>(Windows · Bedrock · Java) |
| **[Dot Publisher](https://github.com/Doteuu-Graphics/Doteuu_Publisher)**<br>도트 퍼블리셔 | 서버 관리자 | 서버와 클라이언트의 모드·설정·공지를 한 번만 정의하면, 서버용·플레이어용 배포 명세를 함께 만들어 GitHub에 올림 | 개발 중 |
| **[Dot Launcher](https://github.com/Doteuu-Graphics/Doteuu_Launcher)**<br>도트 런처 | 플레이어 | 서버가 정한 모드·설정·리소스팩을 자동으로 받아 맞추고 게임을 실행 | 개발 중<br>(Java) |
| **[Dot Core](https://github.com/Doteuu-Graphics/Doteuu_Core)** | 개발자 | 세 제품이 함께 쓰는 공개 파일 명세(`server-manifest` · `client-manifest` · `distribution`)와 공통 코드 | 명세 v1 초안 |

```
             server-manifest.json
  Dot Publisher ───────────────────────▶ Dot Server Engine ──▶ 🖥️ 서버
       │
       │     client-manifest.json · distribution.json
       └───────────────────────────────▶ Dot Launcher ──────▶ 🎮 플레이어
```

## 🧭 우리가 지키는 것

- **따로 써도 완전하게, 함께 쓰면 더 강력하게.** 각 제품은 혼자서도 핵심 기능이 모두 동작합니다. 제품끼리는 공개된 파일 명세와 인증된 API로만 연결되므로, 다른 도구가 같은 명세를 써도 됩니다.
- **서버가 주인공입니다.** 관리 도구가 마인크래프트 서버의 자원을 빼앗지 않도록, 할 일이 없을 때는 아무것도 하지 않게 만듭니다.
- **공식 출처만, 동의는 사람이.** 게임과 서버 파일은 공식 출처에서만 받고, EULA에 대신 동의하지 않습니다.
- **내 데이터는 내 것.** 토큰과 비밀번호는 운영체제의 보호 저장소에, 백업은 암호화해서, 클라우드 권한은 필요한 만큼만 씁니다.
- **특정 호스팅에 묶이지 않습니다.** 로컬 폴더, Google Drive, S3 같은 저장소를 골라 쓸 수 있게 합니다.

## 🚧 지금은

모든 제품이 아직 **정식 출시 전**입니다. 저장소는 모두 공개돼 있고, 첫 정식 버전을 준비하고 있습니다.
도트 서버 엔진·퍼블리셔·런처는 GPL-3.0(추가 조항 포함), 도트 코어는 MIT 라이선스입니다.

---

<div align="center">
<sub>

Designed and developed by Doteuu.<br>
Not an official Minecraft product. Not affiliated with Mojang or Microsoft.<br>
Minecraft는 Mojang Synergies AB의 상표입니다.

</sub>
</div>
