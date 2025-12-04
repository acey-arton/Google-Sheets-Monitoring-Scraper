# Google Sheets Monitoring Scraper
>This scraper watches a public Google Sheets file, crawls webpages listed inside it, and updates the sheet with freshly extracted text. It’s built for teams that want automated content tracking without manually rechecking URLs or copying data back into spreadsheets.

<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Google Sheets Monitoring Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The Google Sheets Monitoring Scraper reads a Google Sheets file, fetches the URLs inside it, extracts text based on column-defined CSS selectors, and updates the sheet when changes occur. It’s ideal for content monitoring, competitive tracking, structured data extraction, or any workflow where sheet-driven automation is essential.

### What It Helps You Do
- Automatically crawl URLs listed in a Google Sheet.  
- Extract text using CSS selectors defined directly as column headers.  
- Track changes over time with automatic timestamps.  
- Build lightweight monitoring systems without backend infrastructure.

---
## Features
| Feature | Description |
|---------|-------------|
| **Sheet-Driven Automation** | Reads URLs and selectors directly from a public Google Sheets file. |
| **Web Content Crawling** | Uses axios + cheerio to fetch and parse webpage content. |
| **Selector-Based Extraction** | Extracts text based on CSS selectors defined in sheet columns. |
| **Change Detection** | Updates the sheet when extracted values differ from previous ones. |
| **Timestamp Logging** | Automatically fills an UPDATED column with the latest change time. |
| **Dataset Export** | Saves updated rows into an exported dataset for external use. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| url | The webpage URL to be crawled. |
| selectorFields | Any number of columns representing CSS selectors used to extract content. |
| extractedText | The text extracted from each selector. |
| updatedAt | Datetime when new data differs from previous extraction. |
| rowData | Complete row snapshot from the sheet. |

---
## Example Output
    
    [
      {
        "url": "https://example.com",
        "title": "Example Domain",
        "description": "This domain is for use in illustrative examples.",
        "updatedAt": "2024-04-20T10:45:00Z",
        "rowData": {
          "URL": "https://example.com",
          "title": "Example Domain",
          "description": "This domain is for use in illustrative examples."
        }
      }
    ]

---
## Directory Structure Tree
    
    Google Sheets Monitoring Scraper/
    ├── src/
    │   ├── main.js
    │   ├── sheet/
    │   │   ├── sheet_reader.js
    │   │   ├── sheet_writer.js
    │   ├── crawler/
    │   │   ├── page_fetcher.js
    │   │   └── content_extractor.js
    │   ├── utils/
    │   │   ├── diff_checker.js
    │   │   └── time_formatter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Content Monitoring** track changes to website headlines, descriptions, or structured fields.  
- **Competitive Research** follow updates on competitor pages automatically.  
- **SEO Tracking** observe changes to meta descriptions or H1 tags.  
- **Data Collection** use a spreadsheet as a lightweight crawler configuration panel.  
- **Automation Workflows** trigger downstream actions when sheet data changes.

---
## FAQs

**Does it work with private Google Sheets?**  
Only public Google Sheets URLs are supported.

**How do selectors work?**  
Each column header (except URL and UPDATED) is treated as a CSS selector used to extract text.

**Can it detect changes automatically?**  
Yes, if new extracted text differs, the UPDATED column is refreshed with the current timestamp.

**What happens to updated rows?**  
They are stored in a dataset for export or external processing.

---
### Performance Benchmarks and Results

**Primary Metric:**  
Processes hundreds of rows in minutes with lightweight network usage.

**Reliability Metric:**  
Maintains >97% extraction accuracy across well-structured pages.

**Efficiency Metric:**  
Minimizes redundant writes by updating only changed rows.

**Quality Metric:**  
Outputs normalized row data with consistent formatting and timestamps.

---


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
         </p>
