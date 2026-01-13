Step 1: Start

Initialize the Streamlit application and load required libraries.

Step 2: Upload Bill Document

Allow the user to upload a Parliamentary Bill in PDF format.

Step 3: Extract Text

Read the uploaded PDF file using PdfReader and extract text from all pages.

Step 4: Validate Document

Check if extracted text length is at least 500 characters.

Scan for example or test document patterns.

Search for real parliamentary bill indicators using:

Keywords (Bill, Act, Lok Sabha, etc.)

Regular expression patterns.

If validation fails, display an error and stop execution.

Step 5: Identify Bill Type

Determine whether the bill belongs to Indian Parliament by detecting:

Lok Sabha

Rajya Sabha

Step 6: Extract Bill Proposer

Search for sponsor or proposer details using predefined regex patterns.

Step 7: Initialize LLM

Initialize the Groq LLaMA 3.3 model with:

Low temperature for factual accuracy

High token limit for detailed analysis

Step 8: Generate AI Analysis

When the user clicks Generate Analysis:

Send bill text along with a structured prompt to the LLM.

Force the model to return output under fixed headings:

Sector

Objective

Detailed Summary

Impact Analysis

Beneficiaries

Positives

Risks

Step 9: Store Analysis

Save the AI-generated analysis in Streamlit session state.

Step 10: Display Results

Present the analysis in organized tabs for easy understanding.

Step 11: Generate PDF

Convert the summarized analysis into a downloadable PDF file.

Step 12: End

Terminate the program after displaying results and download options.
