# BMP 파일 포맷
**비트맵**은 이미지를 픽셀 단위로 표현하여 각 픽셀에 색상 정보를 저장하는 그래픽 데이터 구조이다.

BMP 파일 포맷은 다음과 같다.

|No.|블록|설명|
|---|---|---|
|1.|BMP File Header|BMP 파일에 대한 일반 정보를 담고 있다.|
|2.|BMP Info Header|비트맵 그림에 대한 자세한 정보를 담고 있다.|
|3.|Color Table|인덱스 컬러 비트맵에 쓰이는 색의 정의를 담고 있다.|
|4.|Pixel Data|화소 대 화소 단위의 실제 그림을 담고 있다.|

## BMP File Header
|오프셋|크기(byte)|목적|
|---|---|---|
|0|2|BMP 파일을 구분하기 위한 매직넘버. `0x424D`가 할당된다. `ASCII`로 `BM`에 해당된다.|
|2|4|BMP 파일의 총 크기. `file header` + `info header` + `color table` + `pixel data`|
|6|2|예약 필드 1.|
|8|2|예약 필드 2.|
|10|4|BMP 파일에서 픽셀 데이터의 위치를 나타내는 오프셋.|

## BMP Info Header
## Color Table
## Pixel Data
