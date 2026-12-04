
import streamlit as st
import streamlit.components.v1 as components

# -----------------------------
# PAGE CONFIG
# -----------------------------
st.set_page_config(
    page_title="ROC History",
    page_icon="🇹🇼",
    layout="wide"
)

# -----------------------------
# CUSTOM HTML + CSS
# -----------------------------
st.markdown("""
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;700;900&display=swap');

html, body, [class*="css"] {
    font-family: 'Noto Serif TC', serif;
}

.stApp {
    background: #17191c;
    color: #e8e3d8;
}

h1, h2, h3 {
    color: #d9b66f;
}

div.stButton > button {
    background: #353b40;
    color: white;
    border: 1px solid #b99b60;
    border-radius: 5px;
    width: 100%;
    transition: 0.3s;
}

div.stButton > button:hover {
    background: #80683e;
    color: white;
}

.event-card {
    background: #24282c;
    border-left: 5px solid #b99b60;
    padding: 20px;
    border-radius: 8px;
    margin-bottom: 20px;
}

.stat-card {
    background: #24282c;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
    border: 1px solid #555;
}

.footer {
    text-align: center;
    color: #888;
    padding: 30px;
}
</style>
""", unsafe_allow_html=True)


# -----------------------------
# GAME DATA
# -----------------------------
EVENTS = {
    0: {
        "year": 1911,
        "title": "辛亥革命",
        "description": """
        清朝統治逐漸瓦解，各地革命力量興起。
        武昌起義爆發，革命浪潮席捲全國。

        你將面臨一個重大問題：
        中國未來應該走向何種政治制度？
        """,
        "choices": [
            ("支持共和革命", 10, 10, 5),
            ("維持君主立憲", 5, 0, 10),
            ("支持清廷鎮壓革命", -10, 5, 10)
        ]
    },

    1: {
        "year": 1912,
        "title": "中華民國成立",
        "description": """
        中華民國正式成立。
        孫中山出任臨時大總統，
        但南北政治勢力仍存在巨大分歧。
        """,
        "choices": [
            ("推動共和憲政", 15, 5, 0),
            ("與北洋勢力妥協", 5, 10, 5),
            ("建立強勢中央政府", -5, 10, 15)
        ]
    },

    2: {
        "year": 1916,
        "title": "袁世凱逝世",
        "description": """
        袁世凱稱帝失敗後逝世。
        北洋政府內部逐漸分裂，
        各派軍事與政治勢力開始競逐中央權力。
        """,
        "choices": [
            ("支持段祺瑞維持中央政府", 5, 10, 10),
            ("推動南北和平統一", 15, 5, 0),
            ("支持地方軍事自主", -5, 10, 15)
        ]
    },

    3: {
        "year": 1926,
        "title": "國民革命軍北伐",
        "description": """
        國民革命軍開始北伐。
        中國政治版圖再次發生劇烈變化。
        各地軍事勢力面臨重新整合。
        """,
        "choices": [
            ("支持北伐", 10, 10, 15),
            ("維持地方自治", 5, 5, 0),
            ("支持北洋軍閥", -5, 5, 15)
        ]
    },

    4: {
        "year": 1937,
        "title": "全面抗日戰爭",
        "description": """
        中日戰爭全面爆發。
        中華民國面臨嚴峻的國家存亡危機。
        你必須決定國家資源的分配。
        """,
        "choices": [
            ("全力抗戰", 10, -10, 15),
            ("優先發展經濟", 5, 15, -5),
            ("推動外交斡旋", 10, 5, -5)
        ]
    },

    5: {
        "year": 1945,
        "title": "抗戰勝利",
        "description": """
        日本宣布投降，八年全面抗戰結束。
        中華民國成為戰勝國之一。
        然而，國內政治與社會問題仍待解決。
        """,
        "choices": [
            ("推動政治協商", 15, 10, -5),
            ("加強中央集權", -5, 10, 10),
            ("優先重建經濟", 5, 15, 0)
        ]
    }
}


# -----------------------------
# SESSION STATE
# -----------------------------
if "event" not in st.session_state:
    st.session_state.event = 0

if "stability" not in st.session_state:
    st.session_state.stability = 50

if "economy" not in st.session_state:
    st.session_state.economy = 50

if "military" not in st.session_state:
    st.session_state.military = 50

if "history" not in st.session_state:
    st.session_state.history = []


# -----------------------------
# HEADER
# -----------------------------
st.markdown("""
<h1 style='text-align:center; letter-spacing:5px;'>
ROC HISTORY
</h1>
<p style='text-align:center; color:#aaa;'>
中華民國歷史策略模擬
</p>
<hr>
""", unsafe_allow_html=True)


# -----------------------------
# SIDEBAR
# -----------------------------
with st.sidebar:
    st.title("國家狀態")

    st.metric("政治穩定", st.session_state.stability)
    st.progress(max(0, min(100, st.session_state.stability)) / 100)

    st.metric("經濟", st.session_state.economy)
    st.progress(max(0, min(100, st.session_state.economy)) / 100)

    st.metric("軍事", st.session_state.military)
    st.progress(max(0, min(100, st.session_state.military)) / 100)

    st.divider()

    st.subheader("遊戲資訊")
    st.write(f"目前事件：{st.session_state.event + 1}/{len(EVENTS)}")

    if st.button("重新開始"):
        for key in ["event", "stability", "economy",
                    "military", "history"]:
            if key in st.session_state:
                del st.session_state[key]
        st.rerun()


# -----------------------------
# MAIN GAME
# -----------------------------
if st.session_state.event < len(EVENTS):

    event = EVENTS[st.session_state.event]

    st.markdown(
        f"""
        <div class="event-card">
            <h2>{event['year']} 年｜{event['title']}</h2>
            <p style="line-height:2; white-space:pre-line;">
            {event['description']}
            </p>
        </div>
        """,
        unsafe_allow_html=True
    )

    st.subheader("你的決策")

    for i, choice in enumerate(event["choices"]):

        if st.button(choice[0], key=f"choice_{st.session_state.event}_{i}"):

            st.session_state.stability += choice[1]
            st.session_state.economy += choice[2]
            st.session_state.military += choice[3]

            st.session_state.stability = max(
                0, min(100, st.session_state.stability)
            )

            st.session_state.economy = max(
                0, min(100, st.session_state.economy)
            )

            st.session_state.military = max(
                0, min(100, st.session_state.military)
            )

            st.session_state.history.append({
                "year": event["year"],
                "event": event["title"],
                "decision": choice[0]
            })

            st.session_state.event += 1
            st.rerun()

else:

    st.title("歷史篇章結束")

    st.markdown("""
    <div class="event-card">
        <h2>你的歷史已經書寫完成。</h2>
        <p>歷史不只有一種可能性。</p>
        <p>你的每一個決策，都改變了國家的發展方向。</p>
    </div>
    """, unsafe_allow_html=True)

    st.subheader("最終國家狀態")

    col1, col2, col3 = st.columns(3)

    col1.metric("政治穩定", st.session_state.stability)
    col2.metric("經濟", st.session_state.economy)
    col3.metric("軍事", st.session_state.military)

    st.subheader("歷史決策紀錄")

    for item in st.session_state.history:
        st.write(
            f"**{item['year']}｜{item['event']}**"
        )
        st.write(f"決策：{item['decision']}")

    if st.button("重新開始遊戲"):
        st.session_state.clear()
        st.rerun()


# -----------------------------
# FOOTER
# -----------------------------
st.markdown("""
<div class="footer">
    ROC HISTORY · HISTORICAL STRATEGY SIMULATION
    <br>
    History is shaped by decisions.
</div>
""", unsafe_allow_html=True)
