# WEB2D_20231406_PROJECT

Unity 2D 프로젝트입니다.

## 프로젝트 개요
- 2D 게임 프로젝트 개발 실습용 저장소
- Unity 엔진 기반으로 제작
- 게임 로직, 씬 구성, 오브젝트 제어 등을 학습 및 구현

- C#

## 2주차 간단문제 풀기

![alt text](다운로드.png)

# 차이점

화면에 보이는 스프라이트의 크기는 두 경우 모두 2유닛으로 동일하여 결과 화면이 거의 같다. PPU는 스프라이트 에셋(Import Settings)의 속성으로, 이미지 몇 픽셀이 월드 1유닛에 해당하는지를 정한다. PPU를 낮출수록 같은 이미지가 월드에서 더 크게 표현된다. 반면 Transform Scale은 오브젝트(인스턴스)마다 적용되는 배율로, 스프라이트 에셋은 그대로 둔 채 그 오브젝트의 Transform만 확대한다. 따라서 PPU는 같은 스프라이트를 쓰는 모든 오브젝트에 일괄 적용되고, Scale은 해당 오브젝트(와 그 자식)에만 적용된다. 또한 Scale은 콜라이더 크기와 자식 오브젝트, 물리 계산에도 영향을 주지만, PPU는 스프라이트 크기와 그에 맞춘 콜라이더 기본 크기만 바꾼다.

# Q & A

트러블 슈팅: 문제가 생긴 경우 참고하자.
![alt text](image-12.png)

## 3주차 간단문제 풀기

![alt text](image.png)

![alt text](image-1.png)

![alt text](<스크린샷 2026-09-18 140156.png>)

# Q & A

• 오늘의 핵심 정리

• 오브젝트 수와 Draw Call 수는 항상 같은 값이 아니다.

• SRP Batcher는 Draw Call을 감소 x, CPU 렌더링 준비 비용을 줄이는 기
술이다.


• Sprite Atlas는 텍스처를 통합해 배칭 조건을 개선할 수 있지만, 메모리
증가와 같은 대가가 발생한다.


• SRP Batcher에 Sprite Atlas의 조합은 실제 성능 테스트를 통해 검증해
야 한다.



## 4주차 간단문제 풀기


![alt text](성능측정표.png)

 추가분석

기존 #3번 조건(Chunk · Texture Spread Mixed)은 바닥·벽·장식·위험 타일시트 4장을 섞어 쓰기 때문에, 청크마다 참조하는 텍스처가 달라져 DrawCalls가 5개까지 늘어났다. 같은 머티리얼을 쓰더라도 참조하는 텍스처가 다르면 배칭이 끊어지기 때문이다.

여기에 Sprite Atlas를 적용한 #6번 조건에서는 4장의 텍스처시트가 하나의 Atlas 텍스처로 합쳐지면서, 청크들이 다시 동일한 텍스처를 참조하게 되어 DrawCalls가 5 → 2로 줄어들었다. 이는 #1번(Single 텍스처) 조건과 정확히 동일한 수치로, Atlas 적용이 결과적으로 "텍스처 종류를 1종으로 통합"한 것과 같은 효과를 낸다는 것을 실측으로 확인할 수 있었다.

Tris(삼각형 수)는 #3(8,192)과 #6(8,192) 사이에 변화가 전혀 없었다. 이는 Sprite Atlas가 지오메트리(타일 개수·모양)에는 영향을 주지 않고, 오직 텍스처 참조만 통합하는 최적화 기법이기 때문이다. 즉 컬링(Tris 감소)과는 완전히 다른 축의 최적화이며, 3주차에서 배운 "Sprite Atlas = 텍스처 통합으로 배칭 조건 개선"이 타일맵 렌더링에도 동일하게 적용됨을 확인했다.

FPS는 #3(362.9)에서 #6(405.9)으로 약 12% 개선되었다. DrawCalls가 줄어든 만큼 CPU가 렌더 상태를 준비하는 비용(Set Pass Call 포함)이 감소한 결과로 해석할 수 있다.

# 스크린샷(1)
![alt text](image-2.png)

# 스크린샷(2)
![alt text](image-3.png)

# 스크린샷(6)
![alt text](image-4.png)


# Q & A

• 오늘의 핵심 정리

• Tilemap Renderer(Chunk)는 드로우 콜(Draw Call)을 최적화하는 기법
이다.
• 정렬이 필요없는 바닥과 벽은 Chunk 모드를 사용하고, 캐릭터와의 정렬이 중요한 오브젝트만 Individual 모드로 분리한다.

• 병목의 최우선 과제는 드로우 콜 및 SetPass Call 병목을 개선하는 것이다.




## 5주차 간단문제 풀기


# 스크린샷(1)
![alt text](image-5.png)

# 스크린샷(2)
![alt text](image-6.png)

ai모델 이미지
![alt text](player_astronaut.png)

![alt text](image-7.png)


# Q & A

• 오늘의핵심정리

• 카메라: Orthographic Camera의 Size는 화면에 보이는 World Unit을 결정하고, Tilemap은 Chu nk 단위로 컬링되어 Tris가 조금씩 변한다.

• UI : Canvas 분리는 GPU 드로우콜과 CPU 재구성 범위 사이의 선택이다.

• 에셋: AI 이미지는 원본점검(배경· 워터마크· 바닥) → 가공(PPU 64 · 알파 정리) → 프로젝트 규격에 맞는 텍스텨 설정을거쳐야쓸수있다.

• 성능: 규격을맞춘에셋교체는DrawCalls · GPU 메모리를 바꾸지 않는다. 비교는 같은 환경 안에서, 같은 구간을, 여러 번
측정해야 한다.


## 6주차 간단문제 풀기
 6주차 — 색 공간과 아트 가이드

- 색 공간을 Linear로 통일하고, 팔레트 기반 UI/씬 톤 관리 시스템을 구축했습니다.
- SRP Batcher 호환성을 유지하며 틴트 방식별 렌더링 비용을 측정했습니다.
- 접근성(흑백/색약)을 고려해 아이콘·명도 차이로 정보를 구분했습니다.

[아트 가이드 전체 보기 (ArtGuide.md)](./Assets/CG2Week6/ArtGuide/ArtGuide.md)

![팔레트 스와치](./Assets/CG2Week6/ArtGuide/palette_swatch.png)

측정 #1 · #2 · #3 표

![alt text](image-6.png)

흑백-색약
![alt text](preview_던전_(분할_보색)_140224.png)

3-3
![alt text](image-7.png)

용암 순환 테마
![alt text](image-8.png)

던전
![alt text](image-9.png)

# Q&A

오늘의핵심정리

색공간: 프로젝트 초기에 색 공간을 결정이 필요, 색 텍스처 sRGB ON, 데이터 OFF
팔레트: 상태주조색 1 · 보조색 2 · 강조색 1 + 60:30:10 + 색상 조화 규칙
UI상태: Color Tint를 사용할 때 Image는 흰색을 기준으로 한다.
틴트: 각 성능은 실제 프로젝트에서 측정한다. (MPB 방식의 SetPass가 더 높게 측정됨)
톤.가독성: 배경의 분위기와 캐릭터의 가독성을 구분해 설계한다.
문서: 적용된 값에서 자동으로 만든 아트가이드가 팀의 기준





## 7주차 간단문제 풀기

# 7주차요약3줄
노멀 맵은 평면 그림(스프라이트)에 면의 방향(기울기) 정보를 색(RGB)으로 저장하여 입체감을 구현하는 보조 텍스처입니다
입체감을 화면에 나타내려면 빛의 방향이 있는 점 조명(Spot Light 2D)을 사용하고
조명의 'Normal Maps' 설정을 켜야(Accurate) 하며, 이때 메모리와 드로우 콜 등
추가되는 렌더링 비용을 함께 고려해야 합니다

# 측정#1 · #2 · #3 표

![alt text](image-13.png)

# 그림3장(Captures 폴더)
![alt text](measure1_lab_left_right.png)

![alt text](method_ai_enemy_slime.png)

![alt text](week7_normalmap_before_after.png)

# 조명을움직이는짧은GIF · 영상

[▶ 영상 재생 (MP4)](./녹음%202026-11-06%20140042.mp4)


# Q & A

오늘의핵심정리
노멀맵: 색으로적은표면방향· 반드시sRGB OFF
연결: _NormalMap으로연결· 오류가없으니검사
만들기: 높이추측→ 기울기· 캐릭터혼합, 타일밝기
조명: 비용방향있는조명만· Normal Maps를 켜야 보인다
비용: 효과와비은따로판단· 프로젝트마다잰




## 8주차 간단문제 풀기

# 8주차 3줄요약

명암 폭 확장: 어두운 필드의 입체감을 살리기 위해 타일(그림)의 빛 반사율은 밝게 높이고 전역 환경광은 낮춘 뒤 조명을 비춰 화면의 명암 폭을 크게 넓혔습니다.   
2D 그림자 구현: 빛이 벽에 막혀 그림자가 생기도록 타일맵에 Shadow Caster 2D(도형 출처: CompositeCollider2D)를 추가하고 조명의 Shadows 옵션을 활성화했습니다.   
조명 최적화: 그림자 조명은 일반 조명보다 렌더링 비용(DrawCalls, SetPass 등)이 매우 크기 때문에, 플레이어 랜턴이나 횃불처럼 시각적 효과가 큰 핵심 조명에만 선별적으로 켜야 합니다. 


# 1

![alt text](image-14.png)

# 3

![alt text](image-15.png)

# 4

![alt text](image-16.png)

# 6

![alt text](image-17.png)


# 그림week8_before_after.png

![alt text](week8_before_after.png)



# 기둥사이를걷는짧은GIF · 영상

[▶ 영상 재생 (MP4)](./8주차%20움직이는%20영상.mp4)



# Q & A

곱셈: 화면값= 그림×빛· 그림은밝게
환경광: 낮을수록조명의폭이넓다· 그늘에도남는다
조명: Radius · Falloff Strength · 색으로 정한다
그림자: 벽의Shadow Caster 2D + 조명의 Shadows
비용: 그림자조명은비싸다· 수를정해둔다



## 10주차 간단문제 풀기



# 요약3줄

Shader Graph 기반 피격 효과 구현: 색상을 곱하는 기존 SpriteRenderer.color 방식으로는 원본보다 밝아질 수 없어, Fragment 단계에서 Lerp 노드로 원래 텍스처와 플래시 색상을 섞는 SG_HitFlash 셰이더 그래프를 제작했습니다.
HDR 밝기 보정 및 노멀 맵 유지: 조명 영향을 받는 어두운 영역에서도 피격 시 선명한 흰색이 나타나도록 FlashColor를 HDR(Intensity 2)로 설정하고, 기존 입체감을 유지하기 위해 NormalMap을 연결했습니다.
스크립트 연동 및 URP 최적화:스크립트는 _FlashAmount 숫자 하나만 전달해 수천 픽셀의 계산을 GPU에 맡기며, URP의 SRP Batcher 효율을 유지하면서 맞은 적만 하얗게 변하도록 .material 복사본을 사용하고 OnDestroy에서 해제했습니다.


# 측정#1
![alt text](<스크린샷 2026-11-20 121350.png>)

# 측정#3
![alt text](<스크린샷 2026-11-20 131913.png>)

# 측정#5
![alt text](<스크린샷 2026-11-20 141017.png>)

# 측정#6
 ![alt text](<스크린샷 2026-11-20 141024.png>)


 
# 전후 그림


# 전
![alt text](<스크린샷 2026-11-20 141158.png>)

# 후
![alt text](<스크린샷 2026-11-20 141300.png>)


# Shader Graph 창 캡처

![alt text](image-18.png)


# 짧은 GIF

![alt text](<10주차 gif.gif>)



# 10주차 핵심정리

곱하는색:color로는 원래보다 밝게 못만든다.

Fragment: 픽셀마다도는단계· 색 효과는 여기서

Shader Graph: 그래프→ HLSL · Save Asset해야 반영

Reference:틀려도 오류가 없다· 검사로 확인

Sprite Lit: 플래시도 조명을 받는다· 어두우면 HDR

값 넣기: URP는복사본+ Destroy · MPB는 배처에서 빠진다





## 11주차 간단문제 풀기

# 전 그림
![alt text](<스크린샷 2026-11-27 141418.png>)



# 중 그림
![alt text](<스크린샷 2026-11-27 141439.png>)



# 후 그림
![alt text](<스크린샷 2026-11-27 141427.png>)


# 그래프
![alt text](<스크린샷 2026-11-27 141512.png>)


# 값

### 적용 스타일 및 설정 값 (예: 화염 스타일)

| 구분 | 항목 | 설정 값 | 설명 |
| :--- | :--- | :--- | :--- |
| **Material** | `NoiseScale` | `40` | 불꽃이 타들어 가는 무늬 크기 |
| **Material** | `EdgeWidth` | `0.08` | 소멸 경계선 두께 |
| **Material** | `EdgeColor` | 주황 (`1, 0.42, 0.08`) / **Intensity 3** | 어두운 배경에서도 빛나는 발광 경계 색 |
| **Shader Graph** | `Remap` | `In (0, 1)` → `Out (0.10, 0.80)` | 노이즈 유효 범위에 맞춘 진행도 보정 |
| **Script** | `dissolveDuration` | `0.8f` | 사망 후 완전히 사라질 때까지의 연출 시간 |


## 4. 해당 스타일과 값을 고른 이유 (#3 ③)

1. 화염 스타일 (`NoiseScale 40`, `EdgeWidth 0.08`) 선택 이유
   * 몬스터 처치 시 타격감과 소멸 연출이 직관적으로 드러나도록 불에 타서 사라지는 화염 스타일을 적용했습니다. `NoiseScale`을 `40`으로 설정해 스프라이트 해상도 대비 구멍이 너무 잘게 쪼개지거나 뭉개지지 않도록 조절했고, `EdgeWidth`를 `0.08`로 맞추어 타들어 가는 불꽃 경계선이 선명하게 유지되도록 했습니다.
2. `Remap (0.10 ~ 0.80)`으로 진행도를 보정한 이유 (#3 ③)
   * `Simple Noise` 노드가 생성하는 값은 `0~1` 전체에 고르게 퍼져 있지 않고 `0.17~0.70` 부근의 중간 대역에 몰려 있습니다. 보정 없이 `_DissolveAmount`를 그대로 연결하면 진행도 `0.5` 시점에 이미 픽셀의 약 70%가 지워지고 후반부(`0.7~0.9`)에는 아무 변화가 없어 부자연스럽습니다. `Remap` 노드를 통해 입력 `0~1`을 실제 노이즈가 분포한 `0.10~0.80` 구간에 대응시킴으로써, 진행도 `0.5`에서 약 60% 수준이 남고 마지막 `1.0` 순간까지 일정한 속도로 타들어 가도록 개선했습니다.
3. `EdgeColor` HDR Intensity `3` 설정 이유**
    일반 색상(Intensity 1)을 사용하면 2D 조명이 닿지 않는 어두운 그림자 구역에서 몬스터가 죽을 때 경계선이 어둡게 묻혀 소멸 효과가 잘 보이지 않습니다. HDR 모드의 `Intensity`를 `3`으로 높여 어두운 환경에서도 주황빛 불꽃 경계가 스스로 밝게 발광하도록 구성했습니다.





## 12주차 간단문제 풀기


# 12주차 과제 — 전투 이펙트 1종 제작 및 Profiler 성능 측정

## 1. 제작 이펙트 개요
- **이펙트명:** `FX_FrostNova` (빙결 충격파)
- **구성 방식:** 절차적 셰이더(`SG_MagicCircle`) 기반 바닥 룬 링 + `Particle System` 얼음 파편 버스트의 2층 구조
- **기획 의도:** 텍스처 메모리 사용 없이 절차적 셰이더로 회전·맥동하는 마법진 충격파를 표현하고, 단발성 `Burst` 파티클로 타격 순간의 파편 비산을 결합해 시인성과 성능을 동시에 확보함.

---

## 2. 세부 설정값 (Inspector)

### ① 바닥 충격파 링 (`FrostRing` — 절차적 셰이더 `SG_MagicCircle`)
| 속성 (Property) | 설정값 | 역할 |
| :--- | :--- | :--- |
| **Shader / Material** | `SG_MagicCircle` / `M_FrostRing` | 텍스처 0장 기반 극좌표(Polar Coordinates) 절차적 셰이더 |
| **Color** | `#4DD2FF` (하늘색) | 빙결 속성 발광 색상 |
| **RingRadius / RingWidth** | `0.8` / `0.08` | 외곽 링 반지름 및 두께 |
| **Spokes** | `12` | 12마디로 분할된 룬 패턴 생성 (`Step` 노드) |
| **Speed / PulseSpeed** | `3.0` / `4.0` | 초당 회전 속도 및 `Sine → Remap(0.4~1.0)` 맥동 주기 |

### ② 얼음 파편 비산 (`IceShards` — `Particle System`)
| 모듈 | 항목 | 설정값 | 역할 |
| :--- | :--- | :--- | :--- |
| **Main** | Duration / Looping | `0.5` / `Off` | 1회성 폭발 연출 후 자동 종료 |
| **Main** | Start Lifetime | `0.4` | 파편이 짧고 날카롭게 사라지도록 수명 제한 |
| **Main** | Start Speed / Size | `4.0` / `0.15` | 중심에서 외곽으로 빠르게 퍼지는 작은 얼음 조각 |
| **Main** | Start Color | `#A6E9FF` | 밝은 빙결 파편 톤 |
| **Emission** | Rate over Time | `0` | 지속 방출 제거 |
| **Emission** | Bursts | `Time: 0.000 / Count: 25` | 생성 즉시 25개 입자를 한 번에 방출 |
| **Shape** | Shape / Radius | `Circle` / `0.2` | 2D 평면 전방위(360°) 방사형 확산 |

---

## 3. Profiler 성능 측정 결과 (`#6` 기준)

유니티 Profiler (`Window → Analysis → Profiler`)에서 이펙트 생성 및 파티클 갱신 시점(스파이크 프레임)의 CPU 시간과 메모리 할당(`GC Alloc`)을 측정함.

| 측정 항목 | 측정 수치 (스파이크 프레임 기준) | 세부 내역 및 분석 |
| :--- | :--- | :--- |
| **CPU Active Time** | `6.821 ms` (60 FPS 목표 `16.67 ms` 이내) | 전체 프레임 처리 시간 안정권 유지 |
| **GPU Time** | `1.465 ms` | 텍스처 샘플링 없는 절차적 셰이더 사용으로 GPU 부하 최소화 |
| **이펙트 생성 비용 (`Instantiate.Copy`)** | `1.614 ms` | 프리팹 인스턴스화 순간 발생하는 일시적 CPU 스파이크 |
| **파티클 갱신 비용 (`ParticleSystem.UpdateJob`)** | `0.583 ms` | 워커 스레드 잡(Job) 병렬 처리로 메인 스레드 부하 분산 |
| **GC 할당량 (`CG2 Spawn FX`)** | `2.6 KB` (`2,640 B`) | 매 폭발마다 `Instantiate` 호출 시 발생하는 힙 메모리 할당 |
| **GC Collect** | `0.000 ms` | 측정 구간 내 가비지 컬렉션 프레임 드롭 미발생 |

---

## 4. 성능 고찰 및 최적화 결론
1. **절차적 셰이더의 이점:** `SG_MagicCircle`은 외부 텍스처 없이 수학 연산(`Polar Coordinates`, `Smoothstep`, `Step`, `Sine`)만으로 12마디 회전·맥동 링을 렌더링하여 텍스처 메모리 점유(`0장`)와 GPU 부하(`1.465 ms`)를 크게 낮춤.
2. **파티클 수명과 동시 입자 수 관리:** `Rate over Time`을 `0`으로 두고 `Burst(25개)`와 짧은 수명(`0.4초`)을 조합해 불필요한 잔존 파티클 누적(`ParticleSystem.UpdateJob` 부하)을 방지함.
3. **`GC Alloc` 개선 방향:** 단일 재생에서는 `6.821 ms`로 쾌적하지만, 다수의 적이 동시에 폭발할 경우 `Instantiate`로 인한 `2.6 KB`의 반복적인 `GC Alloc`과 `Instantiate.Copy(1.614 ms)` 스파이크가 누적되므로 실전에서는 **오브젝트 풀링(`ObjectPool`)**을 적용해 `GC Alloc`을 최소화해야 함.







# 기말보고서①

## 문제 1. 변경점 표 (7~12주차)

| 주차 | 넣은 것 | 수업의 에디터 측정 (참고값) | 내가 바꾼 값 · 이유 |
| :--- | :--- | :--- | :--- |
| 7 | 노멀 맵 | 입체감 0 → 23.6 · 렌더 텍스처 +3개 · +7.9 MB (#3) | **Normal Map 세기(Bump Scale) 및 마스킹 적용:** 평면 2D 스프라이트에 법선(표면 요철) 정보를 부여해 조명에 따른 입체감을 살리고자 적용함. |
| 8 | 2D 조명 · 그림자 | 그림자 조명 1개 = DrawCalls +8 · SetPass +20 · +3.95 MB (#6) | **Global Light 2D(어둡게) + Point Light 2D · Shadow Caster 2D 배치:** 전체 조도를 낮춰 어두운 분위기를 조성하고, 플레이어·가로등 주변 시야 확보와 벽면 그림자 연출을 위해 추가함. 그림자 연산 부하가 커 핵심 광원 1~2개에만 그림자를 제한 적용함. |
| 10 | 피격 플래시 | DrawCalls · SetPass 같음 (#4) · 복사본은 개수만 는다 (#6) | **SG_HitFlash(`_FlashAmount`: 0 → 1 → 0, 약 0.1초) 적용:** 별도 피격 텍스처 없이 셰이더 그래프 색 보간만으로 피격 타격감을 즉각 전달하기 위함. 원본 머티리얼 공유 시 전체 적이 함께 깜빡이는 문제를 막기 위해 피격 대상만 개별 머티리얼 인스턴스를 제어함. |
| 11 | 디졸브 소멸 | 복사본은 죽는 적만 (#5) · 풀 장부 = 실제 (#6) | **SG_Dissolve(`_Dissolve`: 0 → 1, 불꽃 테두리 두께·색상 설정) 적용:** 적이 사망할 때 즉시 사라지지 않고 타들어가며 소멸하는 연출을 위해 적용함. 오브젝트 풀에서 재사용 시 투명하게 남지 않도록 `OnEnable`에서 `_Dissolve`를 `0`으로 초기화함. |
| 12 | 마법진 · 폭발 · 꼬리 | 폭발 10개 2.97 ms · 흔한 실수 GC 411 → 2640 B (#6) | **SG_MagicCircle(`Spokes 8`, `Speed 45°/초`, `Pulse 0.4~1`) · `FX_Explosion`(3층 파티클) · `Trail Renderer`(`Time 0.15`, `Clear()`) 적용:** 텍스처 없이 회전·맥동하는 마법진과 다층 폭발로 전투 타격감을 높이고, 풀 재사용 시 잔상 선이 남지 않도록 `Init`에서 `_trail.Clear()`를 호출함. |