# the descritption of lpu237 software components

## [lpu230.exe](https://github.com/elpusk/public.lpu237.software/wiki/lpu230.exe)

- lpu23x 의 설정을 변경용 Windows 프로그램.
- [lpu23x software repo](https://github.com/elpusk/public.lpu237.software) 에서 배포하는 모든 installer 에 포함
- Common Tab 에서 System Interface 를 "USB HID Vendor mode" 로 설정 후, Apply 를 하면, 지원되는 dll 파일을 사용 가능

## [tg_lpu237_dll.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_dll.dll)

- 이 dll 이 설치되는 installer 는 아래와 같다
  - [full 32 bits](https://github.com/elpusk/public.lpu237.software/tree/main/full/x86) : 32 비트 버전 설치
  - [full 64 bits](https://github.com/elpusk/public.lpu237.software/tree/main/full/x64) : 64 비트 버전 설치

- System Interface 를 "USB HID Vendor mode" 로 설정 후, 사용
- lpu23x 에서 읽은 마그네틱 카드 데이타를 읽기 위한 dll
- installer 를 설치하면, installer 에 따라 아래의 위치에 설치
  - 32 비트용은 `C:\Program Files (x86)\Easyset\lpu230\bin\components\x86`
  - 64 비트용은 `C:\Program Files\Easyset\lpu230\bin\components\x64`
- 미래 업데이트를 위해, 가능하면 dll 의 위치를 변경하지 말고, 설치된 위치에 있는 dll 을 그대로 로드해서 사용 
- 마그네틱 카드 데이타를 읽는 기본 순서
  1. dll 의 LPU237_dll_on() 호출해서 초기화 
  2. dll 의 LPU237_get_list() 호출해서 연결된 lpu23x 장비 path 리스트 얻음
  3. 위에서 얻은 path 중, 사용할 path 를 인자로, dll 의 LPU237_open() 호출해서 사용할 lpu23x 장비와 통신 연결
  4. dll 의 LPU237_enable() 을 호출해서 dll 이 데이타를 무시하지 않도록 함
  5. dll 의 LPU237_wait_swipe_with_callback() 을 호출해서, 사용자가 카드를 읽으면, 데이타 수신후, 인자로 넘긴 콜백 함수가 호출되도록 설정( 카드 데이타 대기 모드로 진입 )
  6. 사용자는 lpu23x 에 마그네틱 카드를 읽는다
  7. dll 의 LPU237_wait_swipe_with_callback() 의 콜백함수가 호출되면, dll 의 LPU237_get_data() 를 세 번 호출해서, 읽은 ISO1~3 까지 데이터를 얻음. ( 자동으로 카드 데이타 대기 모드해제 )
  8. 더 이상 마그네틱 카드 읽기가 불필요 할때 까지 v~vii 반복
  9. 마그네틱 카드 읽기가 불필요하면, dll 의 LPU237_cancel_wait_swipe() 를 호출(카드 데이타 대기 모드해제)
  10. dll 의 LPU237_disable() 를 호출해서, dll 이 데이타를 무시 하도록 함
  11. dll 의 LPU237_close() 을 호출해서 통신 연결 해제
  12. 프로그램 종료 전, dll LPU237_dll_off() 호출해서 dll 뒤 정리 수행  

## [tg_lpu237_fw.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_fw.dll)

## [tg_lpu237_ibutton.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_ibutton.dll)

## [tg_lpu237_tools.dll](https://github.com/elpusk/public.lpu237.software/wiki/tg_lpu237_tools.dll)

## [OposLpu230.dll](https://github.com/elpusk/public.lpu237.software/wiki/OposLpu230.dll)

## [OposLpu230Lock.dll](https://github.com/elpusk/public.lpu237.software/wiki/OposLpu230Lock.dll)

## [lpu230_opos.exe](https://github.com/elpusk/public.lpu237.software/wiki/lpu230_opos.exe)

## tg_rom.dll

## tg_lpu237_jni.dll

## ng_DevManager.exe

## ng_DDL_hid.dll

## ng_ManagerCtl.exe

## ng_DDL_lpu237.dll

## ng_SSS.exe

## lpu230_update.exe
