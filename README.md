#mission3 
 
1. 실행 방법
실행 환경: Python 3.8 이상 
파일 위치: `main.py`와 동일한 디렉터리에 `data.json` 파일을 배치합니다.
실행 명령어:
  ```bash
  python main.py

import json
import os
import time

EPSILON = 1e-9


# ==========================================
# 1. 유틸리티 및 데이터 정규화 / 검증
# ==========================================
def normalize_label(raw_label: str) -> str:
    """다양한 형태의 라벨('+', 'cross', 'x' 등)을 표준 라벨('Cross', 'X')로 정규화"""
    if not isinstance(raw_label, str):
        return "UNKNOWN"
    val = raw_label.strip().lower()
    if val in ("+", "cross"):
        return "Cross"
    elif val in ("x",):
        return "X"
    return raw_label.strip()


def is_valid_square_matrix(matrix, expected_n: int) -> bool:
    """2차원 배열이 expected_n x expected_n 크기의 유효한 숫자 행렬인지 검증"""
    if not isinstance(matrix, list) or len(matrix) != expected_n:
        return False
    for row in matrix:
        if not isinstance(row, list) or len(row) != expected_n:
            return False
        for val in row:
            if not isinstance(val, (int, float)) or isinstance(val, bool):
                return False
    return True


def generate_pattern(n: int, pattern_type: str) -> list:
    """[보너스 2] N x N 크기의 십자가(Cross) 또는 X 패턴 자동 생성"""
    matrix = [[0.0 for _ in range(n)] for _ in range(n)]
    mid = n // 2
    for i in range(n):
        for j in range(n):
            if pattern_type == "Cross":
                if i == mid or j == mid:
                    matrix[i][j] = 1.0
            elif pattern_type == "X":
                if i == j or (i + j) == (n - 1):
                    matrix[i][j] = 1.0
    return matrix


# ==========================================
# 2. 핵심 MAC 연산 및 최적화 연산
# ==========================================
def compute_mac_2d(pattern: list, filt: list) -> float:
    """2차원 리스트 기반 순수 반복문 MAC 연산"""
    n = len(pattern)
    acc = 0.0
    for i in range(n):
        row_p = pattern[i]
        row_f = filt[i]
        for j in range(n):
            acc += row_p[j] * row_f[j]
    return acc


def flatten_matrix(matrix: list) -> list:
    """2차원 배열을 길이 N^2의 1차원 배열로 평탄화"""
    return [val for row in matrix for val in row]


def compute_mac_1d(flat_pattern: list, flat_filt: list) -> float:
    """[보너스 1] 1차원 평탄화 배열 기반 단일 루프 MAC 연산"""
    acc = 0.0
    for p_val, f_val in zip(flat_pattern, flat_filt):
        acc += p_val * f_val
    return acc


def compare_scores(score_a: float, score_b: float, label_a: str, label_b: str) -> str:
    """허용오차(epsilon) 기반 점수 비교 및 판정"""
    if abs(score_a - score_b) < EPSILON:
        return "UNDECIDED"
    return label_a if score_a > score_b else label_b


def measure_mac_time_ms(pattern: list, filt: list, repeats: int = 10) -> float:
    """I/O를 제외한 순수 MAC 연산 시간을 repeats회 반복 측정 후 평균(ms) 반환"""
    start = time.perf_counter()
    for _ in range(repeats):
        compute_mac_2d(pattern, filt)
    end = time.perf_counter()
    return ((end - start) / repeats) * 1000.0


# ==========================================
# 3. 모드 1: 사용자 입력 (3x3)
# ==========================================
def input_3x3_matrix(name: str) -> list:
    """콘솔에서 3x3 행렬을 입력받고 형식 오류 시 재입력 유도"""
    print(f"{name} (3줄 입력, 공백 구분)")
    matrix = []
    row_idx = 0
    while row_idx < 3:
        line = input(f"  {row_idx + 1}행: ").strip()
        parts = line.split()
        if len(parts) != 3:
            print("  [입력 형식 오류] 각 줄에 정확히 3개의 숫자를 공백으로 구분해 입력하세요.")
            continue
        try:
            row = [float(x) for x in parts]
            matrix.append(row)
            row_idx += 1
        except ValueError:
            print("  [입력 형식 오류] 숫자(정수 또는 실수)만 입력할 수 있습니다.")
    return matrix


def run_mode_1():
    print("\n#---------------------------------------")
    print("# [1] 필터 입력")
    print("#---------------------------------------")
    filter_a = input_3x3_matrix("필터 A")
    print()
    filter_b = input_3x3_matrix("필터 B")

    print("\n#---------------------------------------")
    print("# [2] 패턴 입력")
    print("#---------------------------------------")
    pattern = input_3x3_matrix("패턴")

    # MAC 연산 및 시간 측정 (10회 반복 평균)
    score_a = compute_mac_2d(pattern, filter_a)
    score_b = compute_mac_2d(pattern, filter_b)
    avg_time_ms = measure_mac_time_ms(pattern, filter_a, repeats=10)
    decision = compare_scores(score_a, score_b, "A", "B")

    print("\n#---------------------------------------")
    print("# [3] MAC 결과")
    print("#---------------------------------------")
    print(f"A 점수: {score_a:.16f}" if abs(score_a - round(score_a, 4)) > 0 else f"A 점수: {score_a}")
    print(f"B 점수: {score_b:.16f}" if abs(score_b - round(score_b, 4)) > 0 else f"B 점수: {score_b}")
    print(f"연산 시간(평균/10회): {avg_time_ms:.4f} ms (연산 횟수: 9)")
    if decision == "UNDECIDED":
        print(f"판정: 판정 불가 (|A-B| < {EPSILON})")
    else:
        print(f"판정: {decision}")


# ==========================================
# 4. 모드 2: data.json 분석
# ==========================================
def run_mode_2(json_path: str = "data.json"):
    if not os.path.exists(json_path):
        print(f"\n[오류] '{json_path}' 파일을 찾을 수 없습니다. 같은 폴더에 파일을 배치해주세요.")
        return

    try:
        with open(json_path, "r", encoding="utf-8") as f:
            data = json.load(f)
    except json.JSONDecodeError as e:
        print(f"\n[오류] JSON 파싱 실패: {e}")
        return

    raw_filters = data.get("filters", {})
    raw_patterns = data.get("patterns", {})

    print("\n#---------------------------------------")
    print("# [1] 필터 로드 및 정규화")
    print("#---------------------------------------")
    normalized_filters = {}  # { size_int: {"Cross": matrix, "X": matrix} }

    for size_key, filter_dict in raw_filters.items():
        try:
            n = int(size_key.split("_")[1])
        except (IndexError, ValueError):
            print(f"✗ 잘못된 필터 키 형식 무시: {size_key}")
            continue

        normalized_filters[n] = {}
        for f_label, f_mat in filter_dict.items():
            std_label = normalize_label(f_label)
            if is_valid_square_matrix(f_mat, n):
                normalized_filters[n][std_label] = f_mat
            else:
                print(f"✗ {size_key} ({std_label}) 필터 크기/형식 오류")

        loaded_labels = ", ".join(normalized_filters[n].keys())
        print(f"✓ {size_key:<7} 필터 로드 완료 ({loaded_labels})")

    print("\n#---------------------------------------")
    print("# [2] 패턴 분석 (라벨 정규화 적용)")
    print("#---------------------------------------")
    total_count = 0
    pass_count = 0
    fail_cases = []
    sample_inputs_by_size = {}  # 성능 측정용 샘플 보관

    for pat_key, pat_obj in raw_patterns.items():
        total_count += 1
        print(f"-- {pat_key} ---")

        # 1) 패턴 키에서 N 추출 (예: size_5_1 -> 5)
        parts = pat_key.split("_")
        if len(parts) < 3 or parts[0] != "size" or not parts[1].isdigit():
            reason = "잘못된 패턴 키 형식 (size_{N}_{idx} 아님)"
            print(f"결과: FAIL ({reason})\n")
            fail_cases.append((pat_key, reason))
            continue

        n = int(parts[1])
        matrix = pat_obj.get("input")
        expected_raw = pat_obj.get("expected")
        expected = normalize_label(expected_raw)

        # 2) 필터 존재 여부 및 입력 행렬 크기 검증
        if n not in normalized_filters or "Cross" not in normalized_filters[n] or "X" not in normalized_filters[n]:
            reason = f"size_{n}에 해당하는 정상 필터가 존재하지 않음"
            print(f"결과: FAIL ({reason})\n")
            fail_cases.append((pat_key, reason))
            continue

        if not is_valid_square_matrix(matrix, n):
            reason = f"입력 패턴 크기 불일치 (기대 크기: {n}x{n})"
            print(f"결과: FAIL ({reason})\n")
            fail_cases.append((pat_key, reason))
            continue

        # 성능 측정용 정상 데이터 저장
        if n not in sample_inputs_by_size:
            sample_inputs_by_size[n] = (matrix, normalized_filters[n]["Cross"])

        # 3) MAC 연산 및 판정
        cross_score = compute_mac_2d(matrix, normalized_filters[n]["Cross"])
        x_score = compute_mac_2d(matrix, normalized_filters[n]["X"])
        decision = compare_scores(cross_score, x_score, "Cross", "X")

        print(f"Cross 점수: {cross_score}")
        print(f"X 점수: {x_score}")

        if decision == expected:
            pass_count += 1
            print(f"판정: {decision} | expected: {expected} | PASS\n")
        else:
            if decision == "UNDECIDED":
                reason = f"동점(UNDECIDED) 처리 규칙 (|Cross-X| < {EPSILON})"
            else:
                reason = f"판정 불일치 (예측: {decision}, 정답: {expected})"
            fail_cases.append((pat_key, reason))
            print(f"판정: {decision} | expected: {expected} | FAIL ({reason})\n")

    # ==========================================
    # 5. 성능 분석 (3x3, 5x5, 13x13, 25x25)
    # ==========================================
    print("#---------------------------------------")
    print("# [3] 성능 분석 (평균/10회)")
    print("#---------------------------------------")
    print(f"{'크기':<10} {'2D 평균(ms)':<15} {'1D 최적화(ms)':<16} {'연산 횟수(N²)'}")
    print("-" * 58)

    target_sizes = [3, 5, 13, 25]
    for sz in target_sizes:
        if sz in sample_inputs_by_size:
            pat_mat, filt_mat = sample_inputs_by_size[sz]
        else:
            # 3x3 등 data.json에 없는 크기는 패턴 생성기로 자동 생성해 측정
            pat_mat = generate_pattern(sz, "Cross")
            filt_mat = generate_pattern(sz, "Cross")

        avg_2d_ms = measure_mac_time_ms(pat_mat, filt_mat, repeats=10)

        # 보너스 1: 1D 평탄화 배열 성능 측정
        flat_p = flatten_matrix(pat_mat)
        flat_f = flatten_matrix(filt_mat)
        start_1d = time.perf_counter()
        for _ in range(10):
            compute_mac_1d(flat_p, flat_f)
        avg_1d_ms = ((time.perf_counter() - start_1d) / 10) * 1000.0

        print(f"{sz}×{sz:<7} {avg_2d_ms:<15.4f} {avg_1d_ms:<16.4f} {sz * sz}")

    # ==========================================
    # 6. 결과 요약 리포트
    # ==========================================
    print("\n#---------------------------------------")
    print("# [4] 결과 요약")
    print("#---------------------------------------")
    print(f"총 테스트: {total_count}개")
    print(f"통과: {pass_count}개")
    print(f"실패: {len(fail_cases)}개")

    if fail_cases:
        print("\n실패 케이스:")
        for cid, msg in fail_cases:
            print(f"- {cid}: {msg}")


# ==========================================
# 메인 진입점
# ==========================================
def main():
    print("=== Mini NPU Simulator ===")
    print("[모드 선택]")
    print("1. 사용자 입력 (3x3)")
    print("2. data.json 분석")

    while True:
        choice = input("선택: ").strip()
        if choice == "1":
            run_mode_1()
            break
        elif choice == "2":
            run_mode_2("data.json")
            break
        else:
            print("잘못된 선택입니다. 1 또는 2를 입력하세요.")


if __name__ == "__main__":
    main()
