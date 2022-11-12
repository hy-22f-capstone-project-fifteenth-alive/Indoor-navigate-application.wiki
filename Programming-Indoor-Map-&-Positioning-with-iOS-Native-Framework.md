Mentioned in Capstone Weekly Meeting [20221110 Apple indoor program 조사 공유](https://github.com/hy-22f-capstone-project-fifteenth-alive/Indoor-navigate-application/wiki/20221110---Apple-indoor-program-%EC%A1%B0%EC%82%AC-%EA%B3%B5%EC%9C%A0) 

## 키워드

Apple MapKit Framework, Apple CoreLocation Framework, IMDF, Apple Survey App, SLAM Problem, WIFI SLAM Algorithm

## 개요

Apple MapKit, MapKitJS Framework 기반 Indoor Positioning은 Apple 기기의 CoreLocation Framework를 기반으로 이루어진다.

CoreLocation Framework는 GPS, Wifi 신호 등을 기반으로 실내외 현재 위치를 유동적으로 파악하여주며 이를 앱 혹은 iOS Safari에서 접근할 수 있다.

써드파티 앱에서 MapKit Framework 와 실내 데이터를 통합하기 위해서는 IMDF 파일 포맷으로 실내 공간 정보를 관리해야 한다.

## IMDF

### Introduction

Apple에서 정의한 공간 데이터 Specification

여러 개의 GeoJSON 파일 및 Manifest 파일 등으로 구성

CAD, BIM, GIS 파일 등을 IMDF 파일로 Convert할 수 있음

### IMDF Components

- Building Footprint: base ground 정보. 지도상 위치 등 정보 포함 Geo referencing으로 외부와 내부 공간간 연결 역할
- Level: building footprint 위 층계 나타냄
- Units: 층계 위 방, 복도, 엘리베이터, 에스컬레이터 등 구성 요소
- Openings: Unit에 접근하는 통로 (문)
- Kiosks: 키오스크
- Labels and icons: 개별 구성 유닛 식별하는 이름과 아이콘
- Sections: 구분할 수 있는 유닛 그룹

## Process of Indoor Program using Apple Indoor Maps and Positioning

### 1. Building Owner join the Apple Indoor Maps Program

공간 데이터 관리자가 Indoor Map Program에 등록하여 Organization 생성

Organization 생성되면 대표 관리자가 조직 관리 인원 등록 가능, 팀원별, venue별 관리 지정 가능

### 2. Create IMDF by Converting Floor Plans to IMDF

IMDF는 애플에서 자체적으로 관리하는 공간 정보 데이터 포맷이며 GeoJSON기반의 리소스와 Manifest 등의 파일로 구성되어있다.

IMDF 파일 내에는 공간의 실외 지도상 위치 정보, 층계, 유닛, 출입구 등 정보를 개별 파일로 포함한다.

첫번째로 서비스할 공간 정보를 제작하기 위해 CAD나 BIM, GIS 포맷의 공간 정보를 IMDF 포맷으로 변경해준다.

애플에서 해당 소프트웨어를 제공하지는 않으며 CAD 정보를 IMDF 포맷으로 변환해주는 툴을 사용하여 파일을 생성해줄 수 있다. (Apple 자료에 의하면 Safe사의 소프트웨어를 이용해 변환하는것을 고려하라고 안내하고 있다.)

- [ ]  CAD 정보 IMDF로 변환하는 소프트웨어 리서치
    - [ ]  Safe Software - FME (유료 라이센스)
    - [ ]  다른 오픈소스 소프트웨어 있는지 조사

### 3. Validate IMDF using IMDF Sandbox

생성된 IMDF 파일은 IMDF Sandbox를 이용하여 검증할 수 있다.

IMDF Sandbox는 애플에서 제공하는 웹 기반 IMDF 에디터 및 툴킷이다.

IMDF Sandbox 콘솔에서 업로드된 IMDF 파일에 존재하는 이슈들을 진단하고 이를 해결할 수 있다.

- 특정 유닛의 정보 기입 확인
- 특정 유닛으로의 출입구 존재 여부 확인

### 4. Enable Indoor Positioning by Performing Indoor Survey

collecting figerprint 

iOS Survey 앱을 이용해서 실내 공간 정보에 대한 조사를 진행한다. 여기서 조사라 함은 SLAM 방식을 기반으로 Wifi 시그널을 수집, 이를 지도 작성 및 위치 특정에 활용하는 것이다.

애플에서 Indoor Suvery App을 제공하는 것은 일반적인 엔터프라이즈에서 실내 위치 정보를 수집하고 생성하는 것이 어려운 일이기 때문에 SLAM 기반으로 iOS 기기에서 조사할 수 있는 앱을 제공하는 것이다.

Survey 앱 기능:

- 공간 Indoor Positioning 활성화
- 공간에 대한 Indoor Positioning이 활성화된 후 성능 테스트
- 변경된 AP 정보에 맞추어 성능 최적화

![Example of using Indoor survey app in shopping center](https://help.apple.com/indoorsurvey/ko.lproj/Art/S0009_PostDepartmentStore.png)

Apple Indoor Survey 앱을 이용한 쇼핑센터 Research Map 예시

Survey 앱 사용 방식:

- Survey 앱에서 미리 업로드된 IMDF 포맷 실내 지도 데이터를 불러온다.
- Wifi가 실행된 상태에서 조사를 시작한다.
- 현재 조사할 층을 선택한다.
- IDMF를 기반으로 생성된 지도상에서 현재 자신의 위치를 지정한다.
- 조사를 시작한 후 지도상의 랜드마크를 찍고 이를 따라 이동하며 위치 정보를 지속적으로 생성한다.

### 5. Add Indoor Maps to Your App

조사를 마친 지도 데이터는 iOS의 Mapkit 혹은 MapkitJS를 이용해 지도에 통합할 수 있다.

- [ ]  Map data 어디에서 가져오는건지 조사 (IMDF에 위치정보 Integration? 아니면 ABR IMDF Sandbox 통해서 다운로드?)

## 리서치 후 단상

- iOS CoreLocation Framework 사용시 사용자 위치 특정 및 공간 탐색 자체는 난이도가 내려갈 것 같다.
- 그 이전에 서비스 제공하기 위해 IMDF 파일을 생성하고 검증, 관리하는 부분이 생각보다 까다로워보이며 외부 소프트웨어에 의존적인 부분이 있다.
    - Converting GIS to IMDF - Safe Software FME
    - Validating IMDF - Apple IMDF Sandbox
- 이런 문제들은 다른 오픈소스 프레임워크 사용한다 해도 존재할 것 같은데?
    - [ ]  오픈소스 프레임워크 기반 실내 위치정보 프로그래밍시 프로세스 리서치
    - [ ]  ArcGIS Runtime API와의 비교

## Reference

---

[[Introducing the Indoor Maps Program - WWDC19 - Videos - Apple Developer](https://developer.apple.com/videos/play/wwdc2019/245/)](https://developer.apple.com/videos/play/wwdc2019/245/)

IMDF 파일 구성 및 Indoor Map에서의 활용 프로세스

[[Adding Indoor Maps to your App and Website - WWDC19 - Videos - Apple Developer](https://developer.apple.com/videos/play/wwdc2019/241/)](https://developer.apple.com/videos/play/wwdc2019/241/)

IMDF 파일 이용해 Mapkit 기반 Indoor Map 프로그래밍 프로세스

[[FME | Data Integration Platform | Safe Software](https://www.safe.com/fme/)](https://www.safe.com/fme/)

FME 소프트웨어 소개

[[Indoor Mapping: Exchanging data between ArcGIS Indoors and IMDF](https://youtu.be/05kg2C5rwqc)](https://youtu.be/05kg2C5rwqc)

FME 소프트웨어를 이용해 ArcGIS 실내 정보를 IMDF 포맷으로 변환

[[Additional Resources - Apple Indoor Maps and Positioning](https://register.apple.com/resources/indoor/program/additional_resources#viewing-and-testing-imdf)](https://register.apple.com/resources/indoor/program/additional_resources#viewing-and-testing-imdf)

IMDF 포맷 사용 가이드 공식 문서

[[애플은 실내에서 WiFi 신호를 수집하는 앱(Indoor Survey)을 왜 private하게 릴리즈 했나?](https://medium.com/loplat/%EC%95%A0%ED%94%8C%EC%9D%80-%EC%8B%A4%EB%82%B4%EC%97%90%EC%84%9C-wifi-%EC%8B%A0%ED%98%B8%EB%A5%BC-%EC%88%98%EC%A7%91%ED%95%98%EB%8A%94-%EC%95%B1-indoor-survey-%EC%9D%84-%EC%99%9C-private%ED%95%98%EA%B2%8C-%EB%A6%B4%EB%A6%AC%EC%A6%88-%ED%96%88%EB%82%98-4a9a1fd0209)](https://medium.com/loplat/%EC%95%A0%ED%94%8C%EC%9D%80-%EC%8B%A4%EB%82%B4%EC%97%90%EC%84%9C-wifi-%EC%8B%A0%ED%98%B8%EB%A5%BC-%EC%88%98%EC%A7%91%ED%95%98%EB%8A%94-%EC%95%B1-indoor-survey-%EC%9D%84-%EC%99%9C-private%ED%95%98%EA%B2%8C-%EB%A6%B4%EB%A6%AC%EC%A6%88-%ED%96%88%EB%82%98-4a9a1fd0209)

Apple Indoor Survey 앱 소개 및 단상

[](https://help.apple.com/indoorsurvey/#/apda18f239ce)

Apple Indoor Survey 앱 사용 설명서 공식 문서

[Simultaneous localization and mapping](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping)

SLAM: Simultaneous Locatiozation and Mapping problem **동시적 위치추정 및 지도작성 문제** 소개 위키

> Herranz, F., Llamazares, A., Molinos, E., Ocaña, M., & Sotelo, M. A. (2016). WiFi SLAM algorithms: An experimental comparison. *Robotica, 34*
(4), 837-858. doi:https://doi.org/10.1017/S0263574714001908 - Wifi SLAM Algorithm 비교
>