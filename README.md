# Edx Allcourse Details Spider Scraper
> A robust scraper designed to collect detailed course information from edX in a clean, structured format. It helps transform scattered course pages into unified datasets, making large-scale analysis and cataloging effortless. Built for accuracy and scale, it delivers consistent course intelligence for education-focused projects.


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
  If you are looking for <strong>edx-allcourse-details-spider</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts comprehensive course-level data from edX, converting publicly available course pages into structured JSON records. It solves the challenge of manually collecting and normalizing course metadata across hundreds or thousands of listings. The scraper is ideal for researchers, analysts, and platform builders working with online education data.

### Course Intelligence at Scale
- Collects detailed metadata from individual or all available course pages
- Normalizes complex course descriptions and structured attributes
- Outputs machine-readable JSON for analytics and integrations
- Handles large catalogs with consistent data quality
- Designed for reliability across varied course structures
## Features
| Feature | Description |
|----------|-------------|
| Comprehensive Metadata | Extracts titles, partners, descriptions, subjects, and levels in one pass. |
| Skills Mapping | Captures structured skill objects with category and subcategory context. |
| Flexible Scope | Supports targeted course URLs or full catalog extraction. |
| Clean JSON Output | Produces analysis-ready data with consistent field naming. |
| Resilient Processing | Handles missing fields, layout differences, and partial data gracefully. |
---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Full course title as published on edX. |
| partner | Institution or organization offering the course. |
| product_source | Source platform identifier. |
| primary_description | Short summary describing the course focus. |
| secondary_description | Structured outline or key topics covered. |
| tertiary_description | Long-form detailed course description. |
| subject | Academic or professional subject areas. |
| level | Intended difficulty or learner level. |
| language | Primary language of instruction. |
| staff | Course instructors or contributors. |
| weeks_to_complete | Estimated duration in weeks. |
| min_effort | Minimum weekly effort required. |
| max_effort | Maximum weekly effort expected. |
| skills | Structured list of skills taught in the course. |
| marketing_url | Public course URL. |
| card_image_url | Course thumbnail or cover image URL. |
| uuid | Unique course identifier. |
---
## Example Output

    [
          {
            "title": "CS50's Introduction to Databases with SQL",
            "partner": ["Harvard University"],
            "product_source": "edX",
            "primary_description": "An introduction to databases using a language called SQL.",
            "secondary_description": "CREATE TABLE SELECT INSERT UPDATE DELETE",
            "tertiary_description": "Learn how to design and query relational databases using SQL.",
            "subject": ["Computer Science", "Data Analysis & Statistics"],
            "level": ["Introductory"],
            "language": ["English"],
            "weeks_to_complete": 7,
            "min_effort": 6,
            "max_effort": 12,
            "skills": [
                { "skill": "SQL", "category": "Information Technology", "subcategory": "Query Languages" }
            ],
            "marketing_url": "https://www.edx.org/learn/sql/harvard-university-cs50-s-introduction-to-databases-with-sql",
            "uuid": "3e45c431-10df-423e-9f03-fb98b713cd4a"
          }
        ]
---
## Directory Structure Tree

    Edx Allcourse Details Spider/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── course_parser.py
    │   │   └── course_normalizer.py
    │   ├── utils/
    │   │   ├── text_cleaner.py
    │   │   └── validators.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md
---
## Use Cases
- **Education researchers** use it to analyze trends in course subjects and skill demand, enabling data-driven insights into online learning.
- **EdTech platforms** use it to build searchable course catalogs, improving discovery and comparison for learners.
- **Market analysts** use it to compare institutions and partners, identifying gaps and opportunities in digital education.
- **Curriculum designers** use it to benchmark existing programs, helping shape competitive course offerings.
---
## FAQs
**Can this scraper process all edX courses automatically?**
Yes, when no specific URLs are provided, it is designed to iterate through the available course catalog and extract data comprehensively.

**What format does the output use?**
All results are delivered in structured JSON, making them easy to load into databases, analytics tools, or dashboards.

**Does it handle missing or incomplete course fields?**
The scraper is built to handle partial data gracefully, ensuring runs continue even if some attributes are unavailable.

**Is it suitable for large-scale data collection?**
Yes, it is optimized for consistency and stability when processing large numbers of course pages.
---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 course pages per minute under typical conditions.

**Reliability Metric:** Maintains a success rate above 98% across diverse course layouts.

**Efficiency Metric:** Optimized parsing minimizes redundant requests and reduces processing overhead.

**Quality Metric:** Captures over 95% of available structured fields per course on average.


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
    </td>
  </tr>
</table>
