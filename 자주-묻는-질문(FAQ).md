
***

### Q. Vox Populi 모드는 어디서 받을 수 있나요?  

[커뮤니티 패치 깃허브](https://github.com/LoneGazebo/Community-Patch-DLL/releases)  

이 곳에서 최신 버전의 Vox Populi 모드를 받으실 수 있습니다. 가장 최신 버전이 가장 위로 올라오게 되는데 최신 글에서 ▶ Assets을 눌러주면 🔽 Assets으로 바뀌면서 그 아래에 파일들이 나옵니다. 이 중 .exe 라는 형식으로 된 것이 설치 파일입니다. 이걸 받아서 설치를 해주시면 됩니다.  

일반적으로는 그냥 다음만 계속 눌러주면 설치가 끝납니다만, 만일 EUI를 설치하고 싶지 않거나 43 문명 선택을 추가하고자 하신다면 중간에 선택지가 나오기 때문에 무작정 다음만 누르시면 안 됩니다. 기본 경로에 문명 5가 설치되어 있지 않다면, 마지막으로 문명 5가 설치된 곳을 선택해달라는 말이 한 번 나오니 어디에 설치하셨는지 찾아주시면 됩니다.  

***

### Q. 이전 버전에서 업데이트 할 때는 이전 버전을 지워줘야 하나요?  

설치 프로그램에는 이전 버전을 삭제하는 (정확히는 모드가 설치되는 경로의 현재 내용물을 지워주는) 기능이 내장되어 있습니다. 근데 저도 습관상 자꾸 지우게 되는 건 안 비밀. 다만, 언인스톨은 없어 아예 지우고자 하시면 수동으로 직접 지워주셔야 합니다.  

***

### Q. 모드와 모드팩을 지우고 싶어요!  

모드 설치 경로: C:\Users\당신의계정명\문서(Documents)\My Games\Sid Meier's Civilization 5\MODS  
모드팩 설치 경로: C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization V\Assets\DLC  

모드와 모드팩은 기본적으론 저 경로에 설치됩니다. **MP_MODSPACK, UI_bc1, VPUI, UI_CustomModScreen, UI_SukMainMenu, VT** 이렇게 6개 폴더를 통째로 지우면 됩니다.  

***

### Q. 모드팩으로 하는데 오른쪽 위에 있던 메뉴가 몇 개 사라졌어요!  

모드팩을 만들 때 마다 기본 경로 기준으로 C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization V\Assets\DLC\MP_MODSPACK\Mods\(1) Community Patch\Core Files\Overrides 폴더에 InGame.lua파일이 만들어집니다. 이 파일은 기본 문명 5 UI 정보가 담긴 파일로 Overrides(강제로 덮어 씌우는) 항목에 들어가 있어 VP용 EUI로 나와야할 UI가 기본 문명 5 UI로 나오는 문제가 발생합니다. 그래서 배포하기 전에 이걸 지워야 비로소 모드팩이 완성됩니다.  

근데 제가 이걸 까먹고 빼먹는 실수를 곧잘합니다. (...) 혹시라도 모드팩에 이 파일이 여전히 존재한다면, 지우고 쓰시면 정상 작동합니다. 다만, 지우실 때 조심하셔야 하는 게 저 경로 말고도 다른 폴더에도 InGame.Lua 파일이 존재하는지라 잘못 지우면 정상 작동하지 않는 불상사가 발생하니 경로를 꼭 확인해주세요. 불편을 끼쳐드려 죄송합니다.  

***

### Q. 멀티플레이가 이상하게 진행되는 것 같아요!  

VP 공식 모드팩 제작자의 발언에 따르면, 멀티 플레이를 할 때마다 아래에 있는 cache 폴더의 내용물을 전부 비우라고 합니다. 이러면 깨끗하게 새로운 게임을 할 수 있고, 문제가 생길 가능성을 줄여준다고 합니다.  

C:\Users\당신의계정명\문서(Documents)\My Games\Sid Meier's Civilization 5\cache  

***

### Q. 모드팩에서 커뮤니타스 지도를 하고 싶어요!  

원본 VP의 모드팩도 갖고 있는 문제로 그냥은 VP에 내장된 지도를 사용할 수가 없습니다. VP에 있는 지도들을 문명 5의 지도 폴더에 복사해야지만 가능합니다. 다른 지도도 이렇게 문명 5의 지도 폴더에 넣어서 즐기실 수 있습니다.  

1. 기본 설치 경로 기준으로 아래의 경로(모드팩의 지도 스크립트 폴더)에 있는 지도 스크립트 파일들을 모두 복사하세요.  
C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization V\Assets\DLC\MP_MODSPACK\Mods\(2) Vox Populi (v 17)\Mapscripts  

2. 기본 설치 경로 기준으로 아래의 경로(문명 5의 지도 폴더)에 복사한 지도 스크립트 파일들을 모두 붙여 넣으세요.  
C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization V\Assets\Maps  

***

### Q. VP용 IGE(InGame Editor for VP)를 쓰고 싶어요!  

이미 IGE가 포함되어 있습니다만, 따로 추가해서 쓰려는 분들은 현재 VP용 IGE의 마지막 업데이트가 2023년에 멈춰 있어 최신 버전의 VP에서 제대로 동작하지 않는 문제가 있으니 아래의 방법을 참고하세요.  
  
1. [VP용 IGE](https://forums.civfanatics.com/threads/ingame-editor-for-vp.679650/)를 다운로드 받으세요.  
2. IGE_API_Data.lua 파일을 [이 파일](https://forums.civfanatics.com/attachments/ige_api_data-zip.711758/)로 새로 교체하세요.    
3. IGE_API_Terrain.lua 파일을 [이 파일](https://forums.civfanatics.com/attachments/ige_api_terrain-zip.714924/)로 새로 교체하세요.  

***

### Q. 모드팩을 직접 만들고 싶으십니까?  

[모드팩 제작법(영문)](https://civ-5-cbp.fandom.com/wiki/Creating_a_Modpack)  

혹시 모드팩을 직접 만들어보고 싶은 분은 깨끗하게 설치된 문명 5에 모드팩으로 만들고 싶은 원하는 모드를 전부 설치하고 위 글의 설명을 그대로 따라하세요.  

그리고 모드팩을 만들기 전에 문명 5 게임 설정에서 조언과 관련된 기능은 다 끄셔야 합니다. TutorialChecks.lua파일의 pPlayer에 문제가 있다고 Lua 콘솔 창에 오류를 끝도 없이 도배를 하기에 콘솔 입력 자체를 못 하는 문제가 생깁니다.  

그리고 콘솔 창에 CreateMP() 입력하는 부분은 내가 입력하는 게 전혀 보이지 않기 때문에 안 보이는 곳에서 입력을 해야 합니다. 새까만 콘솔 화면에 클릭 한 번 하시고 Tab키 한 번 누르시고 CreateMP() 입력을 하고 엔터 키를 누르시면 알아서 진행을 할 겁니다. 마지막에 done이 나올 때 까지 기다리시면 됩니다.  

만일 모드팩에 UI를 수정하는 모드가 있다면 완성된 모드팩 폴더에서 지워야 할 파일이 하나 있습니다. 기본 경로 기준으로 아래의 경로로 이동해 “InGame.lua” 파일을 삭제하세요.  

C:\Program Files (x86)\Steam\steamapps\common\sid meier's civilization v\Assets\DLC\MP_MODPACK\Mods\(1) Community Patch\Core Files\Overrides  

***