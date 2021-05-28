# AZtec Software to HDF5 data format

## 1. 원본 파일명 변경
rpl, raw, emsa, txt 파일명을 모두 동일하게 수정<br />
(txt 파일 내용을 확인하여, Image Resolution이 맞는 txt 파일을 선택)

```powershell
D:\> dir

    디렉터리: D:\

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2021-03-15     15:47            681 Al.txt
-a----        2021-03-15     15:47      184549376 EDS Data 2.raw
-a----        2021-03-15     15:47            186 EDS Data 2.rpl
-a----        2021-03-15     15:47            522 LAYERED IMAGE.txt
-a----        2021-03-15     15:47          16677 Map Sum Spectrum.emsa
-a----        2021-03-15     15:47            681 O.txt
-a----        2021-03-15     15:47            681 Si.txt

D:\> mv 'Map Sum Spectrum.emsa' 'EDS Data 2.emsa'
D:\> mv 'Al.txt' 'EDS Data 2.txt'

D:> dir

    디렉터리: D:\

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2021-03-15     15:47          16677 EDS Data 2.emsa
-a----        2021-03-15     15:47      184549376 EDS Data 2.raw
-a----        2021-03-15     15:47            186 EDS Data 2.rpl
-a----        2021-03-15     15:47            681 EDS Data 2.txt
-a----        2021-03-15     15:47            522 LAYERED IMAGE.txt
-a----        2021-03-15     15:47            681 O.txt
-a----        2021-03-15     15:47            681 Si.txt

```

## 2. Python 실행
python 실행파일폴더/aztec_to_hdf5.py HDF5파일명<br />
혹은<br />
python -i 실행파일폴더/aztec_to_hdf5.py HDF5파일명<br />

```powershell
D:\> python D:/Programs/aztec_to_hdf5/aztec_to_hdf5.py 'D:/EDS Data 2.emsa'
Load spectral maps...
Save spectral maps to HDF5 format...
Finished.

D:\> dir

    디렉터리: D:\

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2021-03-15     15:47          16677 EDS Data 2.emsa
-a----        2021-05-26     15:44        2443214 EDS Data 2.hdf5
-a----        2021-03-15     15:47      184549376 EDS Data 2.raw
-a----        2021-03-15     15:47            186 EDS Data 2.rpl
-a----        2021-03-15     15:47            681 EDS Data 2.txt
-a----        2021-03-15     15:47            522 LAYERED IMAGE.txt
-a----        2021-03-15     15:47            681 O.txt
-a----        2021-03-15     15:47            681 Si.txt

```