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
  * OposLpu230.dll 와 같은 폴더의 OposLpu230.ini 또는
* Section
  * "event" - event 설정( 모든 버전 )
    * "enable_ertcard_ms_error" 키 - 1 이면 MSR_ERT_CARD 설정인 경우, MSR 읽기 에러 발생하면 event 발생, 0 이면 미발생(기본값). 
    * "enable_erttrack_ms_error" 키 - 1 이면 MSR_ERT_TRACK 설정인 경우, MSR 읽기 에러 발생하면 event 발생(기본값), 0 이면 미발생. 
    * "enable_commuicate_error" - 1 이면 통신 에러시, event 발생(기본값). 0 이면 미발생. 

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


