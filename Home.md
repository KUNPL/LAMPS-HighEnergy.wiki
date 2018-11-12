# 1. 개요
LAMPS-TPC 시뮬레이션 및 소프트웨어는 ROOT의 TTask를 이용한 프레인 워크인
KEBI([Github](https://github.com/KUNPL/KEBI),
[class reference](http://nuclear.korea.ac.kr/~lamps/kebi/index.html),
[Wiki](https://github.com/KUNPL/KEBI/wiki))
를 만들고 이를 베이스로 한 LAMPS-HighEnergy
프로젝트([Github](https://github.com/KUNPL/LAMPS-High))를 만들어서 관리하고 있습니다.

# 2. 설치
### 2.1. 필요한 소프트웨어
- Git
- CMake
- ROOT: v6.10 이상, cmake 설치 (필수)
- Geant4 : v4.10 이상, cmake 설치 (선택)

### 2.2. 다운로드 및 설치
KEBI를 clone 하고 KEBI 폴더 안에 LAMPS-HighEnergy 프로젝트를 clone:
```bash
git clone https://github.com/KUNPL/KEBI kebi
cd kebi
git clone https://github.com/KUNPL/LAMPS-HighEnergy lamps
```

Path 설정:
```bash
echo "export KEBIPATH='$PWD'" >> ~/.bashrc
source ~/.bashrc
```

`.rootrc` 설정:
```bash
echo 'Rint.Logon: $(KEBIPATH)/macros/rootlogon.C' >> ~/.rootrc
```
이 설정 이후 ROOT를 실행할때마다 KEBI 라이브러리를 불러온다.
이를 원하지 않을 경우 `.rootrc` 에서 해당줄을 주석처리 한다.
```bash
#Rint.Logon: $(KEBIPATH)/macros/rootlogon.C
```

`configure.cmake`를 열어서 KEBI_PROJECT_LIST 아래에 lamps 추가:
```bash
# KEBI BUILD Configurations

set(ACTIVATE_EVE      ON  CACHE INTERNAL "")  # Activate Root Eve package
set(CREATE_GIT_LOG    ON  CACHE INTERNAL "")  # Create Git log
set(BUILD_GEANT4_SIM  ON  CACHE INTERNAL "")  # Build Geant4 simulation
set(BUILD_DOXYGEN_DOC OFF CACHE INTERNAL "")  # Build Doxygen API with HTML


set(KEBI_PROJECT_LIST
  # ADD KEBI PROJECT DIRECOTRIES BELOW
  #===================================
  lamps
  #===================================
  # ADD KEBI PROJECT DIRECOTRIES ABOVE
  CACHE INTERNAL ""
)
```

`build` 폴더를 만들어서 cmake로 컴파일:
```bash
mkdir build
cd build
cmake ..
make
```

KEBI가 정상적으로 컴파일 되었다면 루트를 실행하였을 때 "KEBI Library Loaded"라는 메시지가 나온다:
```bash
$ root
KEBI Library Loaded
root [0]
```

함수 `KBRun::PrintKEBI()`로 컴파일 정보를 확인.
```
root [0] KBRun::PrintKEBI()
===============================================
[KEBI] Compiled Information
-----------------------------------------------
  KEBI Version       : master.189.6f34e75
  GETDecoder Version : .
  KEBI Host Name     : nuclear.korea.ac.kr
  KEBI User Name     : guest
  KEBI Path          : /home/guest/kebi
===============================================
root [1]
```

KEBI Version 경우 `[브랜치 이름].[Commit 수].[hash tag]`를 의미함.

# 3. Configuration

[KBParameterContainer](http://nuclear.korea.ac.kr/~lamps/kebi/classKBParameterContainer.html)
클래스로 읽을 수 있는 parameter 파일로 시뮬레이션, digitization, reconstruction 설정을 결정함.

#### tpc_fan.par
* Fan shape pad
* P10 gas: Ar(90%) + CH4(10%)
* Pad plane 직경: 150 mm -> 500 mm
* Pad 개수: 14144 개
* Down stream 에 위치함
* ![alt text](https://nuclear.korea.ac.kr/~lamps/FanShapePads.png "")

### tpc_rec.par

* Rectangular shape pad
* P20 gas: Ar(80%) + CH4(20%)
* Pad plane 직경: 100 mm -> 500 mm
* Pad 개수: 21008 개 (중 잘린 패드 960개)
* Down stream 에 위치함
* ![alt text](https://nuclear.korea.ac.kr/~lamps/RectangularPads.png "")

# 4. MC 시뮬레이션

`kebi/lamps/macros` 폴더로 이동:
```bash
cd $KEBIPATH/lamps/macros
```

geant4 실행파일은 `lamps.mc.g4sim`이며 input은 `geant4 매크로`, `파라미터 파일`을 사용함:
```bash
./lamps.mc.g4sim run_geant4.mac tpc_rec.par
```

위는 IQMD
[Collision 데이터 파일](https://github.com/KUNPL/KEBI/blob/master/input/IQMD_short.gen)은
10개의 이벤트를 담고 있으며
[KBMCEventGenerator](http://nuclear.korea.ac.kr/~lamps/kebi/classKBMCEventGenerator.html)
클래스로 읽는다.

데이터 기본 저장위치: `$KEBIPATH/data/`

# 5. 런

소프트웨어의 작동은
[KBRun](http://nuclear.korea.ac.kr/~lamps/kebi/classKBRun.html)
클래스를 베이스로 한다. KBRun의 input으로는 다음과 같다.
#### Input
* path를 기입하지 않을 경우 `$KEBIPATH/data` 에서 찾음
* `KBRun::SetInputFile("input.root")`

#### Output
* path를 기입하지 않을 경우 `$KEBIPATH/data` 에 저장
* `KBRun::SetOutputFile("output.root")`

#### Detector
* Geometry 및, pad plane 정보를 불러옴
* `KBRun::SetDetector(detector)`

#### Parameter 파일
* Input 파일에 들어있을 경우 자동으로 불러옴
* `KBRun::SetParameterContainer("parameter.par")`

#### Task
* LAMPS-HighEnergy 프로젝트에서 사용하고 있는 `task` 목록은 아래와 같다.
  1. [KBDriftElectronTask](http://nuclear.korea.ac.kr/~lamps/kebi/classLHDriftElectronTask.html)
    : [KBMCStep](http://nuclear.korea.ac.kr/~lamps/kebi/classKBMCStep.html)
    -> [KBPad](http://nuclear.korea.ac.kr/~lamps/kebi/classKBPad.html)
  1. [KBElectronicsTask](http://nuclear.korea.ac.kr/~lamps/kebi/classLHElectronicsTask.html)
  1. [KBPSATask](http://nuclear.korea.ac.kr/~lamps/kebi/classKBPSATask.html)
    : [KBPad](http://nuclear.korea.ac.kr/~lamps/kebi/classKBPad.html)
     -> [KBHit](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHit.html)
  1. [LHTrackFindingTask](http://nuclear.korea.ac.kr/~lamps/kebi/classLHTrackFindingTask.html)
    : [KBHit](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHit.html)
    -> [KBHelixTrack](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHelixTrack.html)
  1. [LHVertexFindingTask](http://nuclear.korea.ac.kr/~lamps/kebi/classLHVertexFindingTask.html)
    : [KBHelixTrack](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHelixTrack.html)
    -> [KBVertex](http://nuclear.korea.ac.kr/~lamps/kebi/classKBVertex.html)

모든 런은 고유 `run-hashtag`가 붙고 로그 파일 `$KEBIPATH/data/kbrun.log`에 시작과 끝 기록을 남긴다.

# Digitization 및 Reconstruction
매크로 `mcreco.C`는 digitization 과 reconstruction을 모두 수행한다.

```bash
root mcreco.C
```

# 6. 데이터 확인하기

### 6.1. 파일의 구조
데이터는 파일에는 `RunHeader`, `ParameterContainer`, 그리고 `data` 트리가 들어간다.

`RunHeader`는 컴파일 정보와 런 정보를 남기고 `ParameterContainer`는 런에 사용한 파라미터 정보를 담는다.
두 오브젝트는
[KBParameterContainer](http://nuclear.korea.ac.kr/~lamps/kebi/classKBParameterContainer.html)
클래스로 저장되어 있으며 `KBParameterContainer::Print()` 함수로 내용을 확인할 수 있다.
```
root [] .ls
TFile**		/Users/ejungwoo/kebi/data/tpc_rec.mcreco.root
 TFile*		/Users/ejungwoo/kebi/data/tpc_rec.mcreco.root
  OBJ: TTree	data	 : 0 at: 0x7f8edd2f0980
  KEY: TTree	data;2
  KEY: TTree	data;1
  KEY: KBParameterContainer	ParameterContainer;1
  KEY: KBParameterContainer	RunHeader;1

root [] RunHeader->Print()
[RunHeader] List of parameters :
  Hash                       s  QjRDBjx
  KEBIVersion                s  master.189.6f34e75
  GETDecoderVersion          s  master.189
  KEBIHostName               s  Mary.local
  KEBIUserName               s  ejungwoo
  KEBIPath                   s  /Users/ejungwoo/kebi
  RunName                    s  
  RunID                      i  -1
  InputFile                  s  /Users/ejungwoo/kebii/data/tpc_rec.mc.root

root [] ParameterContainer->Print()
...
```

트리의 한 엔트리는 한 이벤트에 해당한다.
각 데이터는(`Pad`, `Hit`, `Tracklet`, `Vertex`)는 TClonesArray로 들어가게 된다.
- `data` Tree
  - `Pad` TClonesArray of [KBPad](http://nuclear.korea.ac.kr/~lamps/kebi/classKBPad.html)
  - `Hit` TClonesArray of [KBHit](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHit.html)
  - `Tracklet` TClonesArray of [KBHelixTrack](http://nuclear.korea.ac.kr/~lamps/kebi/classKBHelixTrack.html)
  - `Vertex` TClonesArray of [KBVertex](http://nuclear.korea.ac.kr/~lamps/kebi/classKBVertex.html)

### 6.2. 데이터 읽기
예제)
```c++
void read()
{
  auto run = KBRun::GetRun();
  run -> SetInputFile("tpc_rec.mcreco.root");
  auto tpc = new LHTpc();
  run -> AddDetector(tpc);
  run -> Init();
  run -> Print();

  auto padArray    = (TClonesArray*) run -> GetBranch("Pad");
  auto hitArray    = (TClonesArray*) run -> GetBranch("Hit");
  auto trackArray  = (TClonesArray*) run -> GetBranch("Tracklet");
  auto vertexArray = (TClonesArray*) run -> GetBranch("Vertex");

  run -> GetEntry(0); // run -> GetEvent(0);

  // optional method to look see hits and pads together
  auto padplane = tpc -> GetPadPlane();
  padplane -> SetPadArray(padArray);
  padplane -> SetHitArray(hitArray);

  // pad
  auto pad = padplane -> GetPad(0);
  pad -> Print();
  pad -> Draw();

  // hit
  auto hit = (KBHit*) hitArray -> At(0);
  hit -> Print();

  // helix track
  auto track = (KBHelixTrack*) trackArray -> At(0);
  track -> Print();

  // vertex
  auto vertex = (KBVertex*) vertexArray -> At(0);
  vertex -> Print();
}
```
세부 정보는 각 데이터의 클래스 레퍼런스를 참고하자.

### 6.3. Event display
Event display는 `eve.C` 매크로를 이용하며 파일을 설정하지 않을 경우 마지막 런에서 나온 파일을 불러온다.
```bash
root eve.C
```