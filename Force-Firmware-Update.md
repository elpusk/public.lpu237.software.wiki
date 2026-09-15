# lpu238 europa 를 lpu237 ganymede 로 변경

## firmware 파일 확보

- 2025.09.15 기준으로 최신 firmware 가 저장된 rom 파일을 [repo](https://github.com/elpusk/public.lpu237.firmware/blob/main/lpu23x/lpu23x_00036_sbom.zip) 에서 다운로드
- 다운로드한 파일을 압축해제 후, rom 폴더에 lpu23x_00036.rom 가 있는지 확인한다.

## mapper(lpu230.exe) 를 이용한 강제 펨웨어 변경

- firmware 를 변경 할 msr, ibutton reader 를 연결
- mapper 에서 "Selects Device" 버튼을 눌러 통신채널을 연결
- 하나의 rom 파일에서 수동으로 firmware 를 선택하기 위해, 하단 "information" groupbox 에서 "full info" radio 버튼을 선택
- "Update Firmware" 버튼을 선택 후, 위 애서 다운받은 lpu23x_00036.rom 을 선택 후, 하단의 dropbox 에서 "ganymede" 를 선택.
<img width="482" height="452" alt="image" src="https://github.com/user-attachments/assets/ae4cdcb1-ff5c-46e5-90de-cfd4ba21b653" />

- 업데이트를 시작한다.
- 업데이트 종료 후, "Device Name" 이 "ganymede" 로 변경 되었는지 확인.