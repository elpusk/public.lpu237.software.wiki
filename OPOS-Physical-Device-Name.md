# 기본 정보
- application 개발시, OPOS SO(Service Obejct) 를 지명하는 문자열
- OPOS SO 등록시, 필수 등록 사항
- 64 비트 windows 에서는 HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\OLEforRetail\ServiceOPOS\\[device class key name] 의 subkey name 이다.
- 32 비트 windows 에서는 HKEY_LOCAL_MACHINE\SOFTWARE\OLEforRetail\ServiceOPOS\\[device class key name] 의 subkey name 이다.
- 이 subkey name 의 default data(value name 이 없는 data) 값은 해당 SO 의 ProgID 이어야 한다.
- 이 ProgID 부터 CLSID 를 얻고, CLSID 에서 설치된 SO 의 위치를 얻어 해당 SO 를 사용하게 된다. 
- application이 CCO(Common Control Objct) 를 사용하는 경우, 주어진 Device Name 이 [OPOS Logical Device Name](https://github.com/elpusk/public.lpu237.software/wiki/OPOS-Logical-Device-Name) 인 경우, 자동으로 Physical Device Name 으로 변경하여 SO 를 사용한다.
- application 이 POS for .NET 을 사용 할 경우, Physical Device Name과 [OPOS Logical Device Name](https://github.com/elpusk/public.lpu237.software/wiki/OPOS-Logical-Device-Name) 를 모두 저장하고 있는 [DeviceInfo class](https://learn.microsoft.com/en-us/dotnet/framework/additional-apis/pos-for-net/deviceinfo-class) 개체를 사용하여 SO 를 사용하게 된다. 