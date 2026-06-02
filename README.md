import streamlit as st

# 페이지 제목 설정
st.set_page_config(page_title="영화관 세트 메뉴 시뮬레이터", page_icon="🍿")
st.title("🍿 영화관 세트 메뉴 조합기")
st.write("원하는 팝콘과 음료를 선택하면 가능한 세트 메뉴 조합을 실시간으로 확인해 드립니다!")

st.divider()

# 사이드바에 선택 옵션 구성
st.sidebar.header("🔧 메뉴 옵션 설정")

popcorn_options = st.sidebar.multiselect(
    "🍿 팝콘 종류를 선택하세요",
    ["기본", "카라멜", "어니언"],
    default=["기본", "카라멜", "어니언"] # 초기 기본값
)

drink_options = st.sidebar.multiselect(
    "🥤 음료 종류를 선택하세요",
    ["생수", "탄산 음료"],
    default=["생수", "탄산 음료"] # 초기 기본값
)

# 조합 결과 출력 영역
st.subheader("📋 생성된 세트 메뉴")

# 아무것도 선택하지 않았을 때의 예외 처리
if not popcorn_options or not drink_options:
    st.warning("⚠️ 왼쪽 사이드바에서 팝콘과 음료를 최소 한 개 이상 선택해주세요!")
else:
    # 기존 코드의 중첩 반복문(Nested Loop) 로직 적용
    # 보기 좋게 3열(Column) 그리드로 배치
    cols = st.columns(3)
    
    count = 0
    for popcorn in popcorn_options:
        for drink in drink_options:
            # 3열을 돌아가며 카드 형태로 출력
            with cols[count % 3]:
                st.info(f"**세트 {count + 1}**\n\n🍿 {popcorn} 팝콘\n\n🥤 {drink}")
            count += 1
            
    st.success(f"🎉 총 {count}개의 세트 메뉴 조합이 완성되었습니다!")