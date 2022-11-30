## IMDF

[IMDF Specification 관련 문서](https://register.apple.com/resources/imdf/resources/IMDF.zip)

구성 파일:
- categories_20210728.csv - IMDF Feature Categories
- IMDF_Data_Model_Full.pdf - IMDF Data Model
- IMDF_Data_Model_High_Level.pdf  - IMDF Data Model

## Converting CAD dataset to IMDF

CAD나 DWG 등의 공간 정보 데이터를 IMDF 형식으로 변경하는 데에는 여러 방식이 있다.

### Using FME Program by Safe Software

Safe Software 사의 FME 솔루션은 CAD나 DWG 등 형식의 데이터를 통해 IMDF에서 요구하는 사항을 생성하고 검증하는 것을 돕는다.

IMDF 파일 생성 및 검증을 자동화하는 역할도 수행한다.

https://www.youtube.com/watch?v=geCA_D0M7fs

FME는 학생용 4개월 기간 제한 무료 라이센스를 제공한다(갱신도 가능). 캡스톤 진행 과정에서 필요로 하는 데이터를 일시적으로 추출하고 가공하는 데에는 사용이 가능할 것으로 보인다. 

https://www.safe.com/free-fme-licenses/students/

### Using Open Source Project

GDAL 라이브러리의 Ogr2ogr 프로그램은 서로 다른 공간 정보 포맷의 데이터를 상호 변환하는 기능을 제공한다. GDAL은 DWG, CAD 및 GeoJSON에 대해 드라이버를 제공하므로 이들 사이의 상호 변환이 가능하다.

IMDF 파일은 몇 가지 종류의 정보를 저장하는 GeoJSON 포맷 파일의 집합으로서 CAD 정보를 GeoJSON으로 직접 구성하고 필요한 Manifest를 추가하는 식으로도 진행이 가능하다.

https://www.reddit.com/r/gis/comments/sbura5/open_source_program_that_can_convert_autocad_dwg/

https://gdal.org/programs/ogr2ogr.html#ogr2ogr