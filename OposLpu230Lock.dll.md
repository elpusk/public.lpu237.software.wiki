# 기본 정보
* 이름 - OposLpu230Lock.dll
* 형식 - Windows Common Object Model
* 지원 OS - Windows 10 x86, x64, Windows 11 x64
* 기능
  * i-button 을 읽어, OPOS CCO에 KeyLOck 값을 전달하는 SO(service object).
* library 종속
  * OPOS [CCO v1.14.1](http://monroecs.com/oposccos_current.htm) 에서 이 파일을 사용함.
  * %ProgramFiles(x86)%\Easyset\lpu230\bin\components\x86\tg_lpu237_ibutton.dll 를 내부적으로 사용.
# 설정 파일
* 위치 및 이름(순서 대로 우선 순위)
  * OposLpu230Lock.dll 와 같은 폴더의 OposLpu230Lock.ini 또는
  * %ProgramData%\Elpusk\00000006\OposLpu230Lock\OposLpu230Lock.ini (version 1.14.2 이상)또는 
  * %ProgramData%\Easyset\00000000\OposLpu230Lock\OposLpu230Lock.ini (version 1.14.2 이상)또는
  * Windows API `SHGetFolderPath( NULL,CSIDL_PERSONAL | CSIDL_FLAG_CREATE,NULL,SHGFP_TYPE_CURRENT,sPersonalFolder)`를 호출해서 sPersonalFolder 에서 얻을 수 있는 폴더의 하위 폴더 중 "Elpusk\lpu230\lpu230Lock.ini" (모든 버전) 또는
  * Windows API `SHGetFolderPath( NULL,CSIDL_PERSONAL | CSIDL_FLAG_CREATE,NULL,SHGFP_TYPE_CURRENT,sPersonalFolder)`를 호출해서 sPersonalFolder 에서 얻을 수 있는 폴더의 하위 폴더 중  "Easyset\lpu230\lpu230Lock.ini"(모든 버전)
* Section
  * "LogSetting" - 로그파일 설정( 모든 버전 )
    * "logenable" 키 - 1 이면 로그 파일 생성, 0 이면 미생성.
    * "loglevel" 키 - 3 을 사용.
    * "logtimestemp" - 1 이면 로깅시, timestemp 추가.
    * "logtimetick" - 1 이면 로깅시, system tick 값 추가.
  * "keylock" - mode 설정
    * "size" - 8(기본값) 또는 6. ibutton key 값의 바이트 단위 길이.
    * "generate_exception_setbinaryconversion" - 0(기본값) 또는 1
      * 0 - binaryconversion 기본값이 OPOS_BC_DECIMAL(2)로 설정됨.
        * setbinaryconversion method를 호출해도, exception 발생하지 않음.
        * version 1.14.2 미만에서 발생하는 missing code를 수정함.
      * 1 - binaryconversion 기본값이 OPOS_BC_NIBBLE(1) 로 설정됨. 
        * setbinaryconversion method를 호출하면, exception 발생.
        * version 1.14.2 미만에서 발생하는 missing code.
        * 과거 프로그램 호환성을 위한 값.
        * MS POS.for.net 으로 test 프로그램 작성해 보면, missing 확인 가능.
  * 버전별 차이
    * version 1.14.2 이상에서는 OposLpu230Lock.ini 또는 lpu230Lock.ini 에 모든 session 과 key가 있음.
    * version 1.14.2 미만에서는 OposLpu230Lock.ini 는 "keylock" session 만 있고, lpu230Lock.ini 에 "LogSetting" session 만 있음.
    * version 1.14.2 미만에서는 OposLpu230Lock.ini 는 항상 OposLpu230Lock.dll 과 동일한 폴더에 있어야 함.

* 예시
```

;LPU230Lock OPOS Service object control ini
[LogSetting]
logenable = 0
loglevel = 3
logtimestemp = 1
logtimetick = 1

[keylock]
; ibutton data size 6 byte or 8 bytes( default )
size = 8

; 0 - not generates exception in setbinaryconversion request.( default, from v1.14.2)
; In this case, binaryconversion default value is OPOS_BC_DECIMAL.
;
; 1 - generates exception in setbinaryconversion request.( for compatability, less then v1.14.2)  
; In this case, binaryconversion default value is OPOS_BC_NIBBLE.
; this case is missing code, but older user can be need this action for compatability.
generate_exception_setbinaryconversion = 0
```


