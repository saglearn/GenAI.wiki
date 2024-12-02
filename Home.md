Welcome to the GenAI wiki!

# What is Gen AI 

**Gen AI** is _subset_ of **Deep learning**

![Screenshot 2024-12-02 at 11 22 29 AM](https://github.com/user-attachments/assets/c919fef8-a210-43d6-b794-c355e3eca535)

**Large Language Models (Chat GPT, Google Gemini)**

![Screenshot 2024-12-02 at 11 24 19 AM](https://github.com/user-attachments/assets/39ef92df-2e3f-464a-932b-e99a8dd7e712)


**Deep Learning**

1. Discriminative    2. Generative

![Screenshot 2024-12-02 at 11 31 11 AM](https://github.com/user-attachments/assets/ff27ba23-b1eb-4699-bf02-f5fc2d7ae6f1)

**Examples**:

![Screenshot 2024-12-02 at 11 34 09 AM](https://github.com/user-attachments/assets/922bf2b5-171c-46ad-adac-ecddafcd42cb)

![Screenshot 2024-12-02 at 11 35 42 AM](https://github.com/user-attachments/assets/ab1525ff-a4cd-47f3-beb0-272be2acfd63)
![Screenshot 2024-12-02 at 11 36 24 AM](https://github.com/user-attachments/assets/2c08ecee-62ab-42d2-b6a4-ac4a070bf912)

![Screenshot 2024-12-02 at 11 39 46 AM](https://github.com/user-attachments/assets/ee440ef6-cbc1-46fd-ac35-5563863607ec)


![Screenshot 2024-12-02 at 11 41 48 AM](https://github.com/user-attachments/assets/b1687824-dbf7-44f3-964a-1c1fbcdbed72)

![Screenshot 2024-12-02 at 11 42 54 AM](https://github.com/user-attachments/assets/771f853a-0f1e-4654-b31d-d55fcadf8e5d)


## **app.py**

`from dotenv import load_dotenv`
`load_dotenv()`

`import streamlit as st`
`import os`
`import google.generative as genai`

`genai.configure(api_key=os.getenv("GOOGLE_API_KEY"))`

`model=genai.GenerativeModel("gemini-pro")`


`def get_gemini_response(question):`

  `response=model.generate_content(question)`

  `return response.text`

`#app`

`st.set_page_config(page_title="Q&A Demo")`

`st.header("Gemini LLM Application")`

`input=st.text_output("Input: ", key="input")`

 