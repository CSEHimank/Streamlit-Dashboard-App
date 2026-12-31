# Streamlit-Dashboard-App
Goal: Deploy an interactive Streamlit page rendering charts for historical sales analysis.

1. Implementation Steps (app.py)

1. Input Checks: Check that the uploaded or loaded sales CSV contains required columns (like Date, Sales, Category) and valid date formats.
2. Interactive Filters: Use st.sidebar widgets (st.date_input, st.multiselect) to let users filter historical sales dynamically.
3. Visualizations: Display KPIs with st.metric() and render interactive line/bar charts using st.line_chart() or plotly.express.

import streamlit as st
import pandas as pd
import plotly.express as px

st.set_page_config(page_title="Historical Sales Dashboard", layout="wide")
st.title("Historical Sales Analysis")

def load_data(file) -> pd.DataFrame:
    df = pd.read_csv(file)
    required = {"Date", "Sales", "Category"}
    if not required.issubset(df.columns):
        st.error(f"Dataset must contain columns: {required}")
        st.stop()
    df["Date"] = pd.to_datetime(df["Date"], errors="coerce")
    return df.dropna(subset=["Date", "Sales"])

# Sidebar filter example
uploaded_file = st.sidebar.file_uploader("Upload Sales CSV", type=["csv"])
if uploaded_file:
    df = load_data(uploaded_file)
    categories = st.sidebar.multiselect("Select Categories", df["Category"].unique(), default=df["Category"].unique())
    filtered_df = df[df["Category"].isin(categories)]
    
    st.metric("Total Historical Sales", f"${filtered_df['Sales'].sum():,.2f}")
    fig = px.line(filtered_df.groupby("Date")["Sales"].sum().reset_index(), x="Date", y="Sales", title="Sales Over Time")
    st.plotly_chart(fig, use_container_width=True)

• README.md (New Today - Design Choices):
	• Task 1: Explain why you chose StandardScaler over MinMaxScaler, why silhouette plotting was used instead of just the elbow method (e.g., measures both cohesion and separation), and how you interpreted the chosen \(K\).
	• Task 2: Explain your layout choices (e.g., sidebar for filters to maximize chart space), chart selection (line charts for time-series trends, bar charts for category comparisons), and caching (@st.cache_data) for performance.
• Automated Tests (test_tasks.py using pytest):
	• Write unit tests verifying that empty DataFrames or missing columns trigger your input validation errors, and that find_optimal_k returns valid scores between -1 and 1.
