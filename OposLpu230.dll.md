# 기본 정보
* 이름 - OposLpu230.dll
* 형식 - Windows Common Object Model
* 지원 OS - Windows 10 x86, x64, Windows 11 x64
* 기능
  * MSR 을 읽어, OPOS CCO에 magnetic card data 값을 전달하는 SO(service object).
* library 종속
  * OPOS [CCO v1.14.1](http://monroecs.com/oposccos_current.htm) 에서 이 파일을 사용함.
  * %ProgramFiles(x86)%\Easyset\lpu230\bin\components\x86\tg_lpu237_dll.dll 를 내부적으로 사용.
# 설정 파일
* 위치 및 이름(순서 대로 우선 순위)
  * OposLpu230.dll 와 같은 폴더의 OposLpu230.ini (version 1.8.23 이상)또는
  * %ProgramData%\Elpusk\00000006\OposLpu230\OposLpu230.ini (version 1.8.23 이상)또는 
  * %ProgramData%\Easyset\00000000\OposLpu230\OposLpu230.ini (version 1.8.23 이상)또는
  * Windows API `SHGetFolderPath( NULL,CSIDL_PERSONAL | CSIDL_FLAG_CREATE,NULL,SHGFP_TYPE_CURRENT,sPersonalFolder)`를 호출해서 sPersonalFolder 에서 얻을 수 있는 폴더의 하위 폴더 중 "Elpusk\lpu230\lpu230.ini" 또는
  * Windows API `SHGetFolderPath( NULL,CSIDL_PERSONAL | CSIDL_FLAG_CREATE,NULL,SHGFP_TYPE_CURRENT,sPersonalFolder)`를 호출해서 sPersonalFolder 에서 얻을 수 있는 폴더의 하위 폴더 중  "Easyset\lpu230\lpu230.ini"
* Section
  * "LogSetting" - 로그파일 설정
    * "logenable" 키 - 1 이면 로그 파일 생성, 0 이면 미생성.
    * "loglevel" 키 - 3 을 사용.
    * "logtimestemp" - 1 이면 로깅시, timestemp 추가.
    * "logtimetick" - 1 이면 로깅시, system tick 값 추가.
  * "event" - event 설정
    * "enable_ertcard_ms_error" 키 - 1 이면 MSR_ERT_CARD 설정인 경우, MSR 읽기 에러 발생하면 event 발생, 0 이면 미발생(기본값). 
    * "enable_erttrack_ms_error" 키 - 1 이면 MSR_ERT_TRACK 설정인 경우, MSR 읽기 에러 발생하면 event 발생(기본값), 0 이면 미발생. 
    * "enable_commuicate_error" - 1 이면 통신 에러시, event 발생(기본값). 0 이면 미발생. 
  * 버전별 차이
    * version 1.8.23 이상에서는 OposLpu230.ini 또는 lpu230.ini 에 모든 session 과 key가 있음.
    * version 1.8.23 미만에서는 OposLpu230.ini 는 "event" session 만 있고, lpu230.ini 에 "LogSetting" session 만 있음.
    * version 1.8.23 미만에서는 OposLpu230.ini 는 항상 OposLpu230.dll 과 동일한 폴더에 있어야 함.

* 예시
```
;LPU230 OPOS Service object control ini

[event]
;fire or not error-event when magnetic card reading error in MSR_ERT_CARD setting
;default enable_ertcard_ms_error=0
enable_ertcard_ms_error=0

;fire or not error-event when magnetic card reading error in MSR_ERT_TRACK setting
;default enable_erttrack_ms_error=1
enable_erttrack_ms_error=1

;fire or not error-event when commuication error.
;default enable_commuicate_error=1
enable_commuicate_error=1
```


