# Welcome to the public.lpu237.software wiki!

Description [lpu237 software components](https://github.com/elpusk/public.lpu237.software/wiki/lpu237-software-components)

- 2026.7.24 현재, 지원되는 software components 는 NDM mode 와 direct mode 두 종류로 분류된다.
- 개발 초기에는 하나의 프로세스만 하나의 lpu237과 통신한다는 제한에 따라, 모든 software components은 Windows API 를 사용하여, 직접 lpu237과 통신하는 direct mode 로 설계되었다. 따라서, 한 개의 lpu237를 다수의 프로세스에서 동시에 통신을 시도 한다면, 상황에 따라 프로토콜 혼선의 발생하여, 오류가 발생 할 것이 명확했다. 그 후, 이러한 제한을 제거해 달라는 요청에 따라 NDM mode 가 도입 되어, 다중 프로세스 동기화를 일부 지원하게 되었다.
- magnetic card 읽기 기능은 OPOS 규격에 따라 다중 프로세스 미지원 하며, i-button 읽기 기능은 OPOS 규격에 제한이 없어서, 다중 프로세스 지원하다.
- 여기서 배포되는 [lpu237 software components](https://github.com/elpusk/public.lpu237.software/wiki/lpu237-software-components) 는 Windows 전용으로 native application 개발 시에만 사용 가능하다.
- 여기서 배포되는 [lpu237 software components](https://github.com/elpusk/public.lpu237.software/wiki/lpu237-software-components)는 고객사 요청에 따라 개발되었고, SBOM 도 제공된다
- 리눅스(Debian12 에서 test) 의 native application 과 Web application 개발을 위해서는 여기서 배포되는 installer 를 설치하지 말고, 오픈소스로 개발 중인 [coffee framework second edition](https://github.com/elpusk/publish.framework.coffee.2nd) 와  [javascript library second edition](https://github.com/elpusk/library.js.coffee.2nd)
를 사용해야 한다.
- 안드로이드12 용 설정 프로그램은 오픈소스 형식으로 [lpu237_adr repo](https://github.com/elpusk/device.lpu237_adr) 에서 소스형태로 제공한다.
- 안드로이드12 용 자바 라이브러리는 오픈소스 형식으로 [library.java.lpu237 repo](https://github.com/elpusk/library.java.lpu237) 에서 소스형태로 제공한다.

## [NDM](https://github.com/elpusk/public.lpu237.software/wiki/NDM) mode version
* 이 버전은 lpu237 과 통신 시, ng_DevManager.exe 라는 프로그램이 중간에 memory mapped IPC를 이용하여, 동기화 기능을 제공한다. 
* i-button 읽기 기능을 제공하는 tg_lpu237_ibutton.dll 버전 3.x 는 이 mode를 사용 하여, 다수의 프로세스에게 동시에 읽은 i-button 데이터를 전송 할 수 있다.
* magnetic card 읽기 기능을 제공하는 tg_lpu237_dll.dll 버전 3.x 는 이 mode를 사용 하지만, 하나의 프로세스에게만 magnetic card 데이터를 전송 할 수 있다. 그러나 서로 다른 프로세스에서 tg_lpu237_dll.dll과 tg_lpu237_ibutton.dll 를 동시 사용 가능하다.
* lpu237 firmware 업데이트 기능을 제공하는  tg_lpu237_fw.dll 버전 3.x 는 이 mode를 사용 하지만, firmware 기능 변경이라는 특성 상, 동시에 다수의 프로세스서 사용 할 수 없다.
* lpu237의 중요 설정 값, 변경을 지원하는 tg_lpu237_tools.dll v1.x 는 mode를 사용 한다. 따라서  tg_lpu237_ibutton.dll 도 동시에 사용 가능 하다.
![NDM mode에서 OPOS 이용 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/ndm_opos_app.jpg)<BR>
![NDM mode에서 user 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/ndm_user_app.jpg)<BR>
![NDM mode에서 user 설정 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/ndm_user_setting.jpg)<BR>
![NDM mode에서 user firmware update 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/ndm_user_update.jpg)<BR>

## Direct mode version
* 이 버전은 lpu237 과 통신 시, Windows API 를 사용하여, 직접 통신한다. 따라서 다수의 프로세스가 동시에 lpu237를 사용 할 수 없다.
* i-button 읽기 기능을 제공하는 tg_lpu237_ibutton.dll 버전 1.x, 2.x 는 이 mode를 사용하며, 하나의 프로세스만 정상적으로 i-button 데이터를 전송 받을 수 있다.
* magnetic card 읽기 기능을 제공하는 tg_lpu237_dll.dll 버전 1.x 는 이 mode를 사용하며, 하나의 프로세스만 정상적으로 magnetic card 데이터를 전송 받을 수 있다.
* lpu237 firmware 업데이트 기능을 제공하는  tg_lpu237_fw.dll 버전 1.x 는 이 mode를 사용하며, 하나의 프로세스만 정상적 firmware 를 update 할 수 있다.
* lpu237의 중요 설정 값, 변경을 지원하는 tg_lpu237_tools.dll 는 NDM mode version으로 변경된 후, 요청에 의해 개발되어서, 이 mode 만 사용하는 버전이 없다.
![Direct mode에서 OPOS 이용 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/direct_opos_app.jpg)<BR>
![Direct mode에서 user 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/direct_user_app.jpg)<BR>
![Direct mode에서 user firmware update 프로그램.](https://github.com/elpusk/public.lpu237.software/blob/main/img/direct_user_update.jpg)<BR>
 
## Dual mode version
* 이 버전은 ini 설정 파일을 이용하여, 각 지원 dll 이 Direct mode 또는 NDM mode 를 사용 할 지 결정 할 수 있다.
* i-button 읽기 기능을 제공하는 [tg_lpu237_ibutton.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_ibutton.dll) 버전 4.x 이상 는 이 mode를 지원한다. 
* magnetic card 읽기 기능을 제공하는 [tg_lpu237_dll.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_dll.dll) 버전 4.x 이상 는 이 mode를 지원한다. 
* lpu237 firmware 업데이트 기능을 제공하는  [tg_lpu237_fw.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_fw.dll) 버전 4.x 이상 는 이 mode를 지원한다.
* lpu237의 중요 설정 값, 변경을 지원하는 [tg_lpu237_tools.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_tools.dll) 버전 4.x 이상 는 이 mode를 지원한다.
