# onboard-flight-control-software ver2.0

FACE(Future Airborne Capability Environment) 아키텍처 기반 UAM 탑재 비행제어 소프트웨어 저장소이다.
기능 목록 기반 세그먼트 구현 `face_fcs_functionlist_R2_impl/`를 담고 있다.

## 구성

| 경로 | 내용 |
|---|---|
| `face_fcs_functionlist_R2_impl/common/` | 공통 서비스(bus, context, log, time, 형식 정의) |
| `face_fcs_functionlist_R2_impl/oss/` | 운영체제 관리(태스크, 메모리, BSP) |
| `face_fcs_functionlist_R2_impl/ioss/` | 센서 입력과 구동기 출력 서비스 |
| `face_fcs_functionlist_R2_impl/psss/` | 플랫폼 종속 서비스 |
| `face_fcs_functionlist_R2_impl/pcs/` | 비행 관리와 비행제어 법칙 |
| `face_fcs_functionlist_R2_impl/examples/` | 데모 실행 진입점 |

## build

```bash
cd face_fcs_functionlist_R2_impl
cmake -S . -B build
cmake --build build
```
