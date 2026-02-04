# Research Skills Walkthrough

I have implemented 4 "Data Analyst level" skills to enhance research capabilities with rigorous, sourced data fetching.

## 1. Academic Research (`academic-research`)
**Goal:** specific, high-impact paper discovery.
*   **Source:** Semantic Scholar / ArXiv.
*   **Usage:**
    ```bash
    # Find seminal papers on Transformers
    python skills/academic-research/search_papers.py "Transformers" --sort citationCount
    ```
*   **Analyst Note:** Use the `citationCount` to filter for impact, and check `pdf_url` for direct access.

## 2. US Government Data (`us-govt-data`)
**Goal:** Official compliance and regulatory documents.
*   **Source:** SEC EDGAR (Filings).
*   **Usage:**
    ```bash
    # Get Apple's latest Annual Report
    python skills/us-govt-data/fetch_filing.py AAPL --type 10-K
    ```
*   **Analyst Note:** The script provides the direct `primaryDocumentUrl` on `sec.gov`, which is the golden source for verification.

## 3. Multimedia Search (`media-transcript-search`)
**Goal:** "Ctrl+F" for video/audio.
*   **Source:** YouTube Transcripts.
*   **Usage:**
    ```bash
    # Find "inflation" mentions in a video
    python skills/media-transcript-search/get_transcript.py VIDEO_ID --search "inflation"
    ```
*   **Analyst Note:** Returns a direct URL with timestamp (e.g., `youtu.be/...&t=54s`) for instant verification.

## 4. Statistical Data (`stat-data-fetcher`)
**Goal:** Accurate, non-hallucinated economic numbers.
*   **Source:** World Bank Open Data.
*   **Usage:**
    ```bash
    # Get GDP per capita for US & China
    python skills/stat-data-fetcher/fetch_worldbank.py --indicator NY.GDP.PCAP.CD --country US;CN
    ```
*   **Analyst Note:** Always verify the "date" column, as data is often lagged by 1-2 years.

## Initial Setup
Ensure you have the requests library installed (standard in most envs):
```bash
pip install requests youtube-transcript-api
```
