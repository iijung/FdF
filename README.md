# FdF

고도와 색상이 적힌 지형 파일을 읽어 3D 와이어프레임으로 화면에 그리는 프로그램이다.

42 Seoul의 그래픽 과제로, 선 그리기와 회전 변환을 직접 구현했다. 과제 요구에 더해, 여러 파일을 한 번에 받아 파일마다 창을 하나씩 띄우는 구조를 만들었다.

![t2.fdf](docs/images/t2.gif)

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 |
| 기간 | 2022.11 ~ 2023.01 |
| 인원 | 개인 |
| 언어 | C, MiniLibX |

## 과제 개요

- 요구 사항: `.fdf` 지형 파일을 MiniLibX 창에 와이어프레임으로 표시
- 제약: 그래픽은 MiniLibX만 사용, 선 그리기와 좌표 변환은 직접 구현
- 보너스: 이동, 회전, 확대·축소 구현
- 평가: 125%

## 주요 기능

- 맵 파싱: `고도[,색상]` 격자. 색상 생략 시 흰색, 모자란 열은 고도 0
- 좌표 변환: X·Y·Z축 회전, 확대·축소, 이동
- 선 그리기: Bresenham, 이미지 버퍼에 직접 기록
- 다중 창: 파일마다 창 하나, 창별로 종료
- 화면 안내: 맵 크기, 배율, 회전 각도 표시

| 마우스 | 설명 |
|---|---|
| 좌클릭 드래그 | 이동 |
| 우클릭 드래그 | x, y축 회전 |
| 휠클릭 드래그 | z축 회전 |
| 스크롤 | 확대·축소 |

| 키보드 | 설명 |
|---|---|
| `ESC` | 프로그램 종료 |
| `Tab` | 현재 창 닫기 |
| `Enter` | 회전 초기화 (상단 뷰) |
| `↑` / `↓` | x축 +15도 / -15도 회전 |
| `←` / `→` | y축 +15도 / -15도 회전 |

## 기술 스택

- C
- MiniLibX
  - macOS: 저장소에 포함 (`external/minilibx-macos`)
  - Linux: submodule ([42Paris/minilibx-linux](https://github.com/42Paris/minilibx-linux))
- `libft` (`ft_printf`, `get_next_line` 포함)
- GNU Make
- GitHub Actions (norm 워크플로)

## 빌드 및 실행

```bash
make
unzip data/maps.zip -d data
./fdf data/test_maps/42.fdf
./fdf data/test_maps/42.fdf data/test_maps/pyra.fdf
make fclean
```

- 환경: macOS 또는 Linux (X11, Xext, libbsd 필요)
- submodule: `make`가 자동으로 받는다
- WSL2: [wiki](https://github.com/iijung/FdF/wiki) 참고
- 테스트 맵: `data/maps.zip`

## 아키텍처

```text
external/   MiniLibX (OS별 선택)
lib/        libft
src/
  map/      파일 파싱, 정점 배열
  draw/     좌표 변환, 선 그리기, 안내 문구
  event/    루프 훅, 키보드·마우스 훅
  util/     예외 처리, 디버그 출력
```

- 빌드: 최상위 Makefile이 `external` → `lib` → `src` 순서로 호출, `uname`으로 OS 분기
- 창 단위: 파일 하나가 `struct s_fdf` 하나, 연결 리스트로 관리
- 루프: `mlx_loop_hook`이 리스트를 돌며 `DRAW`면 다시 그리고 `STOP`이면 창을 정리
- 키코드: `event.h`에서 macOS와 Linux 값을 조건부 컴파일로 분리

## 실행 예시

| `42.fdf` | `50-4.fdf` |
|---|---|
| ![42.fdf](docs/images/42.gif) | ![50-4.fdf](docs/images/50-4.gif) |
| **`pylone.fdf`** | **`pyramide.fdf`** |
| ![pylone.fdf](docs/images/pylone.gif) | ![pyramide.fdf](docs/images/pyramide.gif) |
| **`mars.fdf`** | **`t2.fdf`** |
| ![mars.fdf](docs/images/mars.gif) | ![t2.fdf](docs/images/t2.gif) |
| **`julia.fdf`** | **`elem-fract.fdf`** |
| ![julia.fdf](docs/images/julia.gif) | ![elem-fract.fdf](docs/images/elem-fract.gif) |

### 색상 맵 만들기

- 맵 생성기: [42MapGenerator](https://github.com/jgigault/42MapGenerator) (실제 지형의 고도만 출력)
- 색상 추가: 고도 뒤에 `,0xRRGGBB`를 붙인다
- 아래 명령은 고도 구간별로 색을 입힌다 (0 미만, 60 미만, 125 미만, 그 이상)

```bash
awk '{for(i=1;i<=NF;i++){c=($i<0)?"0x1E3A8A":($i<60)?"0x22C55E":($i<125)?"0x92400E":"0xFFFFFF";printf "%s,%s%s",$i,c,(i<NF?" ":"\n")}}' map.fdf > color.fdf
./fdf color.fdf
```

- 예시: 42MapGenerator의 MGDS 데이터와 변환식(M 포맷)으로 만든 제주도 맵 (205x119)

![jeju](docs/images/jeju.gif)

## 개발 과정

### 2024.08 저장소 정리
- 커밋돼 있던 실행 파일 제거, `.gitignore` 추가
- `make` 실행 시 submodule 자동 로드
- `libft` 갱신, `unused-result` 경고 수정

### 2023.12 Makefile 수정과 norm 워크플로 추가
- Makefile의 `.DELETE_ON_ERROR` 지정 수정
- GitHub Actions norm 워크플로 추가 (norminette 버전 오류로 검사는 실행하지 않게 해 둠)
- 종료 시 창 단위 자원 정리 추가

### 2023.01 선 그리기 교체와 마무리
- 선 그리기 알고리즘 교체 (DDA → Bresenham)
- 좌표를 `double`로 변경, `union` 도입
- 기본 뷰를 등각으로 설정, `Tab`으로 창 닫기 추가
- `-ffast-math` 적용, 창 범위를 벗어난 선은 그리기 중단
- `mlx_clear_window` 제거로 화면 깜빡임 해결

렌더링, 이벤트 처리, 맵 파싱을 나눠 모듈마다 책임을 하나씩만 갖게 하고, Makefile이 Linux와 macOS에서 모두 동작하게 하는 데 시간을 썼다. 평가에서 코드가 깔끔하다는 의견을 받았다.

2023-01-16에 평가를 세 번 받았고 세 번 모두 125%와 outstanding 표시를 받았다. 평가 의견에는 OS별 Makefile 처리, 예외 처리 함수, 창을 여러 개 띄우고 하나씩 닫는 구조가 언급됐다.

시스템 프로그래밍 과제만 하다가 처음으로 3D 그래픽을 직접 다뤘다. 결과가 화면에 바로 보이는 작업에서 개발의 다른 재미를 알게 됐다.

### 2022.12 맵 파싱, 이벤트, 그리기 구현
- 이슈 4개(맵 파싱, 이벤트 훅, 이미지 그리기, 정점 처리)로 작업 분리
- 맵 파싱, 키보드·마우스 훅, 이미지 출력 구현
- 메모리 오류(`corrupted size vs .prev_size`)와 맵 누수 수정
- 창 단위 루프와 초기화 함수 리팩터링
- 열 수가 다른 맵(`julia.fdf`)의 파싱 오류 수정

42 과제마다 subject의 보너스와 별개로 스스로 정한 추가 기능을 구현했다. FdF에서는 빠른 테스트를 겸해, 여러 파일을 한 번에 받아 여러 창에서 동시에 확인하는 구조를 만들었다.

### 2022.11 빌드 구조 잡기
- `external`, `lib`, `src`로 나눈 Makefile 구조 작성
- macOS용 MiniLibX 추가

평가와 교육 환경은 macOS였고 집에서는 WSL의 Linux를 썼다. 두 환경에서 같은 명령으로 빌드되게 했다.
