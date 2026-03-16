CHatBIT or Chat Business Intelligence Transformer is an chat-based intelligent BI tool powered by large language models, designed to help users query, analyze, and visualize data through natural language conversations. Built on LangGraph and LangChain ecosystem, it provides chat agents and workflows that support natural language to SQL conversion and streamlined data analysis.

Core Features

Natural Language Interaction: Get data analysis results by asking questions in natural language
Automatic SQL Generation: Convert natural language queries into SQL statements using advanced text2sql workflows with schema linking and well organized prompt engineering
Data Visualization: Generate intuitive data visualizations (via plotly)
Data Catalog Management: Automatically discovers and indexes database table structures, supports flexible catalog storage backends with vector-based or BM25-based retrieval, and easily maintains business explanations for tables and columns as well as optimizes Prompts.
Time Series Forecasting: Forecasting models deployed in-house that can be called as tools
Code Execution: Execute Python code for data analysis and visualization
Interactive Problem-Solving: Proactively ask users for more context when information is incomplete
Persistent Memory: Conversation management and user characteristic memory based on LangGraph checkpointing
MCP Support: Integration with MCP tools by configuration
Knowledge Base Integration: Answer complex questions by combining catalog based knowledge retrival and external knowledge base retrival (via MCP tools)
Web UI Interface: Provide 2 sample UI: simple and streaming web interfaces using Gradio and Streamlit, easy to integrate with other web applications