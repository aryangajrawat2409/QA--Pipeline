###### **Overview**



This project builds an automated pipeline that converts SEC 10-K financial filings into high-quality Question-Answer datasets using LLMs. It extracts text, splits documents into sections, chunks them, generates QA pairs, and verifies answers using model-based grounding.







###### **Pipeline Steps**



1\. Download Filing

&#x09;-Fetch SEC 10-K HTML using requests



2\. Extract Text

&#x09;-Clean HTML using BeautifulSoup



3\. Section Splitting

&#x09;-Identify ITEM 1, 1A, 7, etc.



4\. Chunking

&#x09;-Break large sections into overlapping chunks



5\. QA Generation (LLM)

&#x09;-Generate 2 QA pairs per chunk using GPT-4o-mini



6\. Verification Step

&#x09;-Second LLM call checks if answer is supported by passage



7\. Dataset Creation

&#x09;-Store validated QA pairs in CSV format







###### **Design Choices**

* Two-step LLM pipeline (Generate → Verify) improves accuracy
* Chunking with overlap preserves context across boundaries
* Strict JSON schema enforcement reduces parsing errors
* Rate-limit retry logic improves reliability



###### **Known Limitations**

* LLM hallucination may still pass weak verification cases
* Chunk-based context may miss document-wide relationships
* Rate limits slow down large-scale runs
* HTML parsing may fail for poorly formatted filings





###### **Sample Output**

Stored in 
**data/oracle\_qa\_dataset.csv**





Format:

question

ground\_truth\_answer

source\_passage

question\_type

difficulty





**Scaling**
---

To scale this pipeline for large datasets:



Use async/multiprocessing to process chunks in parallel

Add caching to avoid reprocessing the same sections

Use batch LLM calls to reduce API overhead and cost

Use cheaper models for verification steps

Store intermediate results in a database instead of RAM

Use distributed systems (Celery/Ray/Airflow) for multi-machine processing

