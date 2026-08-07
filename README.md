# CTF Jump Game

Unity 기반 3D 점프 게임을 이용한 사내 리버싱 입문 CTF입니다.

참가자는 점프맵을 직접 플레이하거나 Mono 어셈블리를 분석·수정하여 플래그를 획득할 수 있습니다.

## 실행 방법

배포 ZIP의 압축을 모두 해제한 다음 `CTF_JumpGame.exe`를 실행합니다. 실행 파일과 함께 제공되는 다음 항목을 삭제하거나 다른 위치로 옮기지 마세요.

```text
CTF_JumpGame.exe
CTF_JumpGame_Data/
MonoBleedingEdge/
UnityPlayer.dll
```

## 조작법

| 동작 | 입력 |
| --- | --- |
| 이동 | WASD |
| 점프 | Space |
| 시점 조작 | 마우스 |
| 체크포인트 복귀 | R |
| 마우스 잠금 전환 | Escape |

## 문제 구성

### Challenge 1 — Goal

점프맵을 정상적으로 완주하거나 `Assembly-CSharp.dll`에서 골 지점과 관련된 로직을 분석하세요.

### Challenge 2 — Hidden Ceiling

시작 구역 천장에 숨겨진 요소가 있습니다. `Assembly-CSharp.dll`에서 공개 조건을 찾아 수정한 뒤 천장을 직접 확인하세요.

## 리버싱 대상

```text
CTF_JumpGame_Data/Managed/Assembly-CSharp.dll
```

권장 도구는 dnSpyEx입니다. 게임을 완전히 종료한 상태에서 DLL을 수정하고, 수정 후 Unity 빌드를 다시 실행하지 말고 게임을 바로 실행하세요.

## 개발 환경

- Unity 6.5 (`6000.5.6f1`)
- Windows 64-bit
- Mono Scripting Backend
- Unity-chan 캐릭터 에셋

## 개발자용 빌드

1. Unity Hub에서 `6000.5.6f1`로 프로젝트를 엽니다.
2. `Assets/Scenes/Main.unity`를 열고 변경사항을 저장합니다.
3. Play Mode에서 이동, 점프, 애니메이션 및 UI를 확인합니다.
4. `CTF Tools > Build Windows Mono`를 실행합니다.
5. 결과물은 `Build/Windows`에 생성됩니다.

배포 전에는 두 챌린지의 패치 대상 메서드가 원래 상태인지 확인하세요.

## 라이선스

Unity-chan 관련 에셋은 프로젝트에 포함된 Unity-chan License 문서를 따릅니다. 사내 배포 시에도 해당 라이선스와 표시 요건을 확인하세요.

이 프로젝트는 승인된 사내 교육 및 CTF 환경에서만 사용하세요.
