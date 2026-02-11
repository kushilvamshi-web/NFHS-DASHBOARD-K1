import pandas as pd
import streamlit as st
import matplotlib.pyplot as plt

# ----------------------------
# Page config
# ----------------------------
st.set_page_config(
    page_title="NFHS India Dashboard",
    layout="wide"
)

st.title("📊 National Family Health Survey (NFHS) Dashboard")

# ----------------------------
# Load data
# ----------------------------
@st.cache_data
def load_data():
    file_path = "All India National Family Health Survey.xlsx"
    df = pd.read_excel(file_path)
    return df

df = load_data()

st.success("Data loaded successfully!")

# ----------------------------
# Show raw data
# ----------------------------
with st.expander("🔍 View Raw Data"):
    st.dataframe(df)

# ----------------------------
# Sidebar filters
# ----------------------------
st.sidebar.header("🔎 Filters")

# Detect common columns safely
columns = df.columns.tolist()

state_col = next((c for c in columns if "state" in c.lower()), None)
indicator_col = next((c for c in columns if "indicator" in c.lower()), None)

filtered_df = df.copy()

if state_col:
    states = sorted(df[state_col].dropna().unique())
    selected_states = st.sidebar.multiselect(
        "Select State(s)",
        states,
        default=states[:3]
    )
    filtered_df = filtered_df[filtered_df[state_col].isin(selected_states)]

if indicator_col:
    indicators = sorted(df[indicator_col].dropna().unique())
    selected_indicator = st.sidebar.selectbox(
        "Select Indicator",
        indicators
    )
    filtered_df = filtered_df[filtered_df[indicator_col] == selected_indicator]

# ----------------------------
# KPIs
# ----------------------------
st.subheader("📌 Key Statistics")

numeric_cols = filtered_df.select_dtypes(include="number").columns

kpi_cols = st.columns(len(numeric_cols[:4]))

for i, col in enumerate(numeric_cols[:4]):
    kpi_cols[i].metric(
        label=col,
        value=round(filtered_df[col].mean(), 2)
    )

# ----------------------------
# Charts
# ----------------------------
st.subheader("📈 Data Visualization")

if state_col and numeric_cols.any():
    chart_col = st.selectbox(
        "Select value column for chart",
        numeric_cols
    )

    fig, ax = plt.subplots(figsize=(10, 5))
    filtered_df.groupby(state_col)[chart_col].mean().plot(
        kind="bar",
        ax=ax
    )

    ax.set_ylabel(chart_col)
    ax.set_xlabel("State")
    ax.set_title(f"{chart_col} by State")

    st.pyplot(fig)

# ----------------------------
# Download filtered data
# ----------------------------
st.subheader("⬇️ Download Data")

csv = filtered_df.to_csv(index=False).encode("utf-8")
st.download_button(
    label="Download filtered data as CSV",
    data=csv,
    file_name="nfhs_filtered_data.csv",
    mime="text/csv"
)
